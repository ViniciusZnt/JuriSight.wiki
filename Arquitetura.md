# Arquitetura

Diagramas no modelo **C4** do sistema como ele está hoje. Seguem o mesmo padrão visual e de organização dos diagramas da proposta (C4-PlantUML) e foram refeitos a partir do código e do `docker-compose.prod.yml`.

| Diagrama | O que mostra |
|---|---|
| [Nível 1: Contexto](#nível-1-contexto) | O JuriSight, quem usa e os sistemas externos |
| [Nível 2: Containers](#nível-2-containers) | As peças que rodam em produção e como conversam |
| [Nível 3: Backend API](#nível-3-backend-api) | Os componentes da API: enriquecimento, busca, triagem, resposta |
| [Nível 3: Frontend](#nível-3-frontend) | Páginas, estado e componentes da interface |
| [Nível 3: Pipeline de Ingestão](#nível-3-pipeline-de-ingestão) | Coleta → extração → indexação |
| [Nível 3: Pipeline de Filtros e Provimento](#nível-3-pipeline-de-filtros-e-provimento) | Filtro restrito e classificação do provimento (Jev) |
| [Implantação](#implantação) | Como tudo está distribuído na VPS e no GitHub |

**Fontes:** cada imagem é gerada de um arquivo PlantUML versionado em [`docs/Diagramas/C4-atual/`](https://github.com/ViniciusZnt/JuriSight/tree/main/docs/Diagramas/C4-atual), também disponível em SVG. Os diagramas originais da proposta continuam em [`docs/Diagramas/`](https://github.com/ViniciusZnt/JuriSight/tree/main/docs/Diagramas) como registro da arquitetura da RFC (ChromaDB, embeddings locais, sem Dagster). O que mudou e por quê está em [[Decisões Técnicas|Decisões-Técnicas]].

---

## Nível 1: Contexto

![C4 Nível 1: Contexto](images/c4/C4-Nivel1-Contexto.png)

O advogado envia o PDF do caso e/ou a tese que quer sustentar e recebe acórdãos reais, ordenados pela relevância para a tese. Para isso o JuriSight usa quatro sistemas externos:
- **Jurisprudência Nacional da Justiça do Trabalho (Falcão):** de onde os acórdãos públicos são coletados.
- **OpenAI:** embeddings, triagem e resposta curta. Recebe só textos públicos e a estrutura argumentativa já revisada, **nunca o PDF**.
- **Jev:** classificação do provimento.
- **SMTP:** e-mail de redefinição de senha.

---

## Nível 2: Containers

![C4 Nível 2: Containers](images/c4/C4-Nivel2-Containers.png)

- **Entrada:** o **Caddy** é a única porta para fora. Ele termina o HTTPS e encaminha `/` para o **Front-end** e `/api` para o **Backend**.
- **Backend:** usa o **LLM local** (o PDF não sai do servidor), os três armazenamentos de busca (**Qdrant**, **índice BM25** e **PostgreSQL**, a fonte da verdade) e a OpenAI.
- **Pipeline de dados (Dagster):** alimenta os mesmos armazenamentos, de forma independente da API: coleta, indexa, prepara filtros e classifica o provimento.
- **Observabilidade:** acompanha todos os serviços ([[Observabilidade]]).

---

## Nível 3: Backend API

![C4 Nível 3: Backend API](images/c4/C4-Nivel3-Backend.png)

A espinha central é o caminho de uma busca: **API Routers → Query Builder → Search Pipeline → Hybrid Search → Doc Retriever → Result Formatter**, que devolve os cards na ordem do RRF.

- **À direita, a IA:**
  - o PDF passa pelo **PDF Extractor** e pelo **Query Enrichment** (Llama local), que gera a estrutura argumentativa;
  - depois da busca, o front pede a **Triagem por IA** (nota 0–3 por decisão, em lotes) e a **Resposta** curta, ambas com cache no Postgres.
- **À esquerda:** **Sessão e limite** (cookie httpOnly, Argon2id, limite diário) e o **Filtro restrito**, que só deixa entrar decisões que cumprem todos os filtros.
- **Hybrid Search** é um módulo só ([`query/search/hybrid_search.py`](https://github.com/ViniciusZnt/JuriSight/blob/main/query/search/hybrid_search.py)): busca lexical no BM25, busca vetorial nas duas coleções do Qdrant com o embedding da tese, e fusão por Reciprocal Rank Fusion (k = 60).

---

## Nível 3: Frontend

![C4 Nível 3: Frontend](images/c4/C4-Nivel3-Frontend.png)

- **Linha de cima:** o que toda tela usa. O **App Shell** exige sessão e mostra o histórico; o **Estado do fluxo** guarda os contextos React; o **API Client** é o único ponto que fala com o backend.
- **Linha do meio:** o fluxo do usuário, **Home → Revisão de contexto → Resultados → Detalhe da decisão**.
- **Linha de baixo:** os componentes de cada página.
  - **Filtro restrito**, com autocompletar e contagem ao vivo.
  - **Triagem progressiva**, que reordena a lista lote a lote.
  - **Parecer da pesquisa**, com a resposta gerada.
  - **Card do resultado** e **Painel do provimento**, onde o usuário pode corrigir a classificação.

---

## Nível 3: Pipeline de Ingestão

![C4 Nível 3: Pipeline de Ingestão](images/c4/C4-Nivel3-Pipeline-Ingestao.png)

Três fases, de cima para baixo, rodando como os assets `acervo` e `indices` do Dagster:
1. **Coleta:**
   - o **Orchestrator** percorre datas e páginas, com estado retomável no banco (**Delta Control**);
   - o **Session Minter** abre o portal num Chromium headless para obter os cookies anti-bot;
   - o **Web Scraper** chama a API pública com essa sessão e um intervalo adaptativo entre requisições.
2. **Extração:** o **Doc Builder** monta e valida o `DocumentoJuridico`, com as seções do HTML e o provimento inicial por regex, e o **DB Writer** faz upsert idempotente no Postgres.
3. **Indexação:**
   - o **Doc Source** lê só os documentos novos;
   - o **SAC Chunker** gera os trechos com a ementa como prefixo;
   - o **Poly Embedder** gera os vetores, que vão para o Qdrant, e o **BM25 Builder** grava o índice lexical com troca atômica.

---

## Nível 3: Pipeline de Filtros e Provimento

![C4 Nível 3: Pipeline de Filtros e Provimento](images/c4/C4-Nivel3-Pipeline-Provimento.png)

Depois da indexação, dois conjuntos de assets:
- **Preparo dos filtros:** extrai do texto dispositivos legais, NRs, Temas e Súmulas Vinculantes, e monta o índice de texto usado pelo filtro restrito.
- **Provimento:** o **Classificador Jev** responde resultado, recorrente e quem é favorecido, com probabilidades. **Aplicar provimento** grava o resultado só quando a confiança é ≥ 0,8, e **Sincronizar índices** leva o provimento ao Qdrant e ao BM25 ([[Avaliação e Validação|Avaliação-e-Validação]]).

---

## Implantação

![C4 Implantação](images/c4/C4-Implantacao.png)

- **VPS:** todo o sistema roda numa VPS com Docker Compose, organizado em quatro grupos:
  - **Borda:** o Caddy, único com portas públicas;
  - **Aplicação:** web, api, dagster e ollama;
  - **Dados:** Postgres, Qdrant e `./data`;
  - **Observabilidade.**
- **Deploy:** o **runner self-hosted** do GitHub Actions busca o job de deploy por HTTPS e executa `deploy/atualizar.sh`, sem SSH de entrada ([[Infraestrutura e Deploy|Infraestrutura-e-Deploy]]).

---

## Organização do código

| Pasta | Responsabilidade |
|---|---|
| `scraper/` | Coleta, estado da coleta, classificação do provimento (regex e Jev) |
| `processing/` | SAC Chunking e embeddings Poly-Vector |
| `indexing/` | Qdrant, BM25 e a indexação incremental |
| `query/` | Enriquecimento, busca, filtros e a API |
| `auth/`, `conversations/` | Contas e histórico de busca (sem dependência de HTTP; testáveis isoladamente) |
| `avaliacao/` | Harness de avaliação da busca ([[Avaliação e Validação|Avaliação-e-Validação]]) |
| `pipeline/` | Assets e jobs do Dagster |
| `frontend/` | Next.js (App Router), React, Tailwind |
| `deploy/` | Caddy, Prometheus, Grafana, Loki, Alloy, scripts de deploy e backup |

## Modelo de dados (principal)

| Entidade | Onde | Conteúdo |
|---|---|---|
| `documentos` | Postgres | Acórdão completo: número, tribunal, turma, relator, datas, ementa, fundamentação, dispositivo, provimento, link original |
| `public.provimento_jev`, `public.provimento_correcao` | Postgres | Por acórdão: resultado do recurso, quem recorreu, a quem favorece, com probabilidades e a versão do modelo; e as correções enviadas pelos usuários |
| `public.dispositivo`, `public.documento_dispositivo`, `public.documento_tsv` | Postgres | Dispositivos citados por decisão e índice de texto do filtro restrito |
| `chunks_completo`, `chunks_ementa` | Qdrant | Um ponto por trecho (com a ementa como prefixo, SAC) e um ponto pela ementa de cada acórdão, com um payload mínimo para filtrar |
| Índice BM25 | `./data/index` | Matriz esparsa dos trechos e o provimento de cada um |
| `auth.usuarios`, `public.conversas` | Postgres | Contas (hash Argon2id) e histórico de buscas com versões (só a estrutura revisada e os resultados) |
| `public.triagem_cache`, `public.resposta_cache`, `public.uso_diario` | Postgres | Nota de cada par tese × decisão e respostas geradas (para não pagar de novo) e o limite diário de uso |
