# Problema e Objetivos

## O problema

Escritórios de advocacia trabalhista conduzem centenas de processos ao mesmo tempo, e cada petição precisa de jurisprudência que sustente a tese do cliente, dentro de prazos rígidos.

Ferramentas de busca existem (Falcão, Jusbrasil). O que falta nelas é entender a **intenção argumentativa**: elas devolvem acórdãos *sobre o tema*, mas não dizem se a decisão **fortalece ou enfraquece** a tese que o advogado precisa sustentar. O resultado são horas de leitura para separar o que serve.

As ferramentas com IA generativa resolvem a leitura, mas criam outro problema: **alucinação**, com citação de acórdãos que não existem. Em peça processual, isso é inaceitável.

## Evidência: pesquisa com usuária

Entrevista estruturada com uma assistente jurídica de escritório de médio porte, com atuação em insalubridade e periculosidade (identificação na RFC):

| Dimensão | Achado |
|---|---|
| Volume de trabalho | ~300 processos ativos no escritório |
| Tempo em pesquisa | ~5 horas por semana |
| Ferramenta atual | Falcão |
| Principal limitação | Filtragem genérica, sem alinhamento à tese |
| Experiência com IA | Resultados inexistentes ou alucinados |
| Fator de abandono | Falta de confiabilidade |
| Sistema ideal descrito | "Eu colocaria o contexto e a intenção argumentativa, assim poderiam ser localizados recursos para fortalecer a manifestação." |

## Soluções existentes

| Solução | Ponto forte | Limitação |
|---|---|---|
| Falcão (TST) | Pesquisa simples e pública | Filtros genéricos, sem alinhamento argumentativo |
| Pesquisa de jurisprudência do TST | Filtragem mais robusta | Busca só por palavras-chave |
| Jus AI | Contextualiza o processo a partir de documentos | Alucina nas respostas |

**Diferencial do JuriSight:** recebe a **tese** como entrada (não só palavras-chave), devolve **somente acórdãos reais e indexados**, com link e número do processo, e mostra para cada decisão o resultado do recurso, quem recorreu e a quem favoreceu.

## Público-alvo

Advogados e assistentes jurídicos de direito trabalhista, durante a elaboração de petições. Não precisam saber nada de IA: a interface guia o caminho (ver a página `/guia` da aplicação).

## Objetivos

**Geral:** a partir do caso e da intenção argumentativa do advogado, recuperar acórdãos trabalhistas reais, ordenados pela relevância para a tese e com indicação do desfecho.

**Específicos:**
- Pipeline próprio de coleta e indexação dos acórdãos públicos ([[Pipeline de IA|Pipeline-de-IA]]).
- Extração automática da estrutura argumentativa do PDF ou do texto, revisável pelo advogado antes da busca.
- Busca híbrida (lexical BM25 + semântica) com fusão por Reciprocal Rank Fusion.
- Ordenação final por uma triagem com IA que lê cada ementa contra a tese.
- Classificação do provimento (resultado, recorrente, quem é favorecido) de todo o acervo.
- Interface web onde o advogado envia o caso, revisa o contexto e recebe os resultados.

## KPIs

As metas foram definidas na RFC. A medição atual está em [[Avaliação e Validação|Avaliação-e-Validação]].

| Métrica | Meta (RFC) | Situação |
|---|---|---|
| Tempo de resposta da busca | < 30 s (meta 15 s) | **3 a 5 s** no acervo completo |
| Documentos com fonte real citada | 100% | 100%: o sistema só mostra documentos indexados, com link e número do processo |
| Qualidade da ordenação | Precision@5 ≥ 0,70 · Precision@10 ≥ 0,60 | **P@1 = 0,77** (IC95% 0,59–0,88; 30 teses julgadas por pessoa). P@5 e P@10 não foram medidos (ver [[Avaliação e Validação|Avaliação-e-Validação]]) |
| Acerto do provimento | ≥ 0,90 | **96%** no classificador Jev (98,9% com confiança ≥ 0,8) |
