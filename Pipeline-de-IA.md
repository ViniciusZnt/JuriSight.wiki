# Pipeline de IA

O JuriSight não é "um prompt num LLM". A IA está em várias etapas de um pipeline próprio, e **nenhuma decisão exibida é gerada pelo modelo**: todas vêm do índice, construído com dados coletados pelo projeto.

```mermaid
flowchart LR
    subgraph dados["1. Dados (offline, Dagster)"]
        c["Coleta<br/>Jurisprudência Nacional da JT"] --> pgs[("Postgres<br/>69.349 acórdãos")]
        pgs --> ch["SAC Chunking"] --> emb["Embeddings<br/>Poly-Vector"] --> qd[("Qdrant")]
        ch --> bm[("BM25")]
        pgs --> jev["Classificação do<br/>provimento (Jev)"] --> pgs
    end
    subgraph consulta["2. Consulta (online, API)"]
        u(["PDF e/ou tese"]) --> ext["Extração da estrutura<br/>argumentativa (LLM local)"]
        ext --> rev["Revisão pelo<br/>advogado"] --> hib["Busca híbrida<br/>BM25 + semântica → RRF"]
        hib --> tri["Triagem por IA<br/>nota 0–3 por decisão"] --> resp["Resposta curta<br/>citando só #35;k"]
    end
    qd --> hib
    bm --> hib
```

## 1. Dados

- **Fonte:** a API pública da Jurisprudência Nacional da Justiça do Trabalho (Falcão, `jurisprudencia.jt.jus.br`). O portal exige uma sessão de navegador real (cookies anti-bot), que o *Session Minter* obtém com um Chromium headless. A coleta em si (`scraper/`) usa `requests`, com intervalo adaptativo entre requisições (mínimo de 2 s, que aumenta sozinho quando há erro) e estado no banco para retomar de onde parou.
- **Acervo:** 69.349 acórdãos de 25 tribunais regionais (96% de 2025). Os dados são reais e foram coletados pelo projeto; nenhum dataset pronto foi usado.
- **Orquestração:** em produção, a coleta, a indexação, o preparo dos filtros e a classificação rodam como jobs do **Dagster** (`pipeline/`), com fila de um run por vez e retomada ([[Infraestrutura e Deploy|Infraestrutura-e-Deploy]]).

## 2. Pré-processamento

- **SAC Chunking** (Summary-Augmented Chunking, [arXiv 2510.06999](https://arxiv.org/html/2510.06999)), em `processing/chunking/sac_chunker.py`: o acórdão é dividido em trechos, e cada trecho recebe a **ementa** do próprio documento como prefixo. Assim, um trecho genérico ("nego provimento ao recurso…") não se confunde com o de outro processo parecido.
- **Poly-Vector** ([arXiv 2504.10508](https://arxiv.org/abs/2504.10508)), em `processing/embeddings/poly_vector.py`: duas representações vetoriais com o `text-embedding-3-small` (1536 dimensões). Uma coleção tem um ponto por trecho (conteúdo completo); a outra tem um ponto por acórdão (só a ementa, mais precisa juridicamente). As duas são consultadas e fundidas.
- **BM25** (`bm25s`): índice lexical sobre os mesmos trechos, sem stopwords e sem acentos, carregado por `mmap`.
- **Filtros estruturados:** dispositivos legais, NRs, Temas e Súmulas Vinculantes são extraídos do texto (`query/filtros/`) para permitir o filtro restrito.

## 3. Modelos

| Etapa | Modelo | Onde roda | Por quê |
|---|---|---|---|
| Extração da estrutura argumentativa do PDF ou da tese | Llama 3.2 3B | **Local** (Ollama) | O PDF do caso é confidencial e nunca sai do servidor |
| Sumarização de PDFs longos | Llama 3.2 3B | Local | Documentos maiores que o contexto do modelo são resumidos em blocos |
| Embeddings | `text-embedding-3-small` | OpenAI | Custo único de ~US$ 8 para o acervo; só textos públicos |
| Triagem (relevância 0–3 de cada decisão para a tese) | `gpt-4o-mini`, temperatura 0 | OpenAI | Julga relevância melhor que o cross-encoder que substituiu ([[Avaliação e Validação|Avaliação-e-Validação]]) |
| Resposta curta | `gpt-4o-mini`, temperatura 0 | OpenAI | Escreve só com as decisões que a triagem considerou relacionadas, citando cada uma como `#k` |
| Provimento: resultado, recorrente, quem é favorecido | Jev (`jev-1.13.0`, versão fixa) | API Typesafe, offline | 96% de acerto contra 64,5% da regex |

A estrutura extraída segue um schema validado (`query/enrichment/schema.py`): pedido principal, fatos, condutas, normas, tese central, dispositivos e expressões obrigatórias, tribunais e fase. **O advogado revisa e corrige tudo antes da busca** (UC04): a IA sugere, e quem decide é o advogado.

## 4. Busca híbrida

`query/search/hybrid_search.py` e `query/search/pipeline.py`:

1. A estrutura revisada vira duas consultas: uma **lexical** (pedido, fatos, condutas, normas) para o BM25 e uma **frase semântica** (a tese central) para os embeddings.
2. BM25 e as duas coleções do Qdrant devolvem rankings independentes.
3. **Reciprocal Rank Fusion** (k = 60) funde os rankings sem precisar calibrar escalas de pontuação.
4. Com **filtro restrito**, só entram decisões que cumprem **todos** os filtros (dispositivos, expressões, tribunal, fase). A busca livre fica disponível numa faixa separada.
5. O resultado traz até 50 decisões.

## 5. Pós-processamento

- **Triagem por IA** (`query/search/triagem.py`, `POST /triagem`): o front envia lotes de 10 ementas (dois lotes por vez). A IA dá uma nota de 0 a 3 a cada decisão, na mesma escala do conjunto-ouro, e a lista é reordenada a cada lote. As notas 0 e 1 vão para o fim, recolhidas. Cada par tese × decisão fica em cache: refinar a busca ou reabrir uma conversa não paga de novo. Sem a OpenAI, vale a ordem do RRF.
- **Resposta curta** (`POST /resposta`): recebe só a estrutura revisada e as ementas públicas, nunca o PDF, e cita apenas decisões presentes no resultado. Isso evita a alucinação de acórdãos.
- **Provimento na tela:** cada cartão mostra o desfecho segundo o Jev, com a confiança, e o advogado pode enviar uma correção (`provimento_correcao`), que vira dado de conferência.
- **Validação contínua:** ver [[Avaliação e Validação|Avaliação-e-Validação]].
