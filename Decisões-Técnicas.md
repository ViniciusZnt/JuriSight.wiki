# Decisões Técnicas

As decisões ficam registradas em três lugares do repositório:
- **RFC** ([`docs/RFC 4.2.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/RFC%204.2.md), seção 5.4): as decisões de arquitetura da proposta.
- **Specs de design** ([`docs/superpowers/specs/`](https://github.com/ViniciusZnt/JuriSight/tree/main/docs/superpowers/specs)): um documento por mudança relevante, com "por quê", alternativas e decisão, seguido de um plano de implementação em [`docs/superpowers/plans/`](https://github.com/ViniciusZnt/JuriSight/tree/main/docs/superpowers/plans).
- **Commits e PRs:** mensagens descritivas com o motivo, por exemplo os PRs [#40](https://github.com/ViniciusZnt/JuriSight/pull/40) a [#44](https://github.com/ViniciusZnt/JuriSight/pull/44).

## Decisões da proposta (RFC) mantidas

| # | Decisão | Motivo |
|---|---|---|
| 1 | RAG em vez de LLM puro | No direito, citar acórdão inexistente é erro grave; os resultados vêm sempre do índice |
| 2 | Busca híbrida BM25 + embeddings com RRF | Termos exatos ("NR-15", "art. 193 da CLT") exigem busca lexical; o contexto do caso exige busca semântica |
| 3 | SAC Chunking | Acórdãos do mesmo tema são quase idênticos em trechos isolados; a ementa como prefixo identifica de qual decisão o trecho veio |
| 4 | Enriquecimento da consulta a partir do PDF | O advogado busca o caso específico, não o tema genérico |
| 5 | Provimento como metadado | Permite filtrar e mostrar o desfecho de cada decisão |
| 6 | Sem GraphRAG | As perguntas do dia a dia são de similaridade com a tese, não de navegação entre precedentes |
| 7 | LLM local para o PDF do caso | O documento do cliente não sai do servidor |
| 8 | Poly-Vector (ementa + conteúdo) | Um vetor só captura ou o detalhe ou a tese consolidada |
| 10 | Sumarização hierárquica de PDFs longos | Evita truncar petições e laudos de dezenas de páginas |
| 11 | PostgreSQL como fonte da verdade | O banco vetorial guarda só o necessário para buscar; o documento completo fica no Postgres |

## Evolução em relação à RFC

| Quando | Mudou | De → Para | Por quê | Evidência |
|---|---|---|---|---|
| jul/2026 | Embeddings | `nomic-embed-text` local → `text-embedding-3-small` (OpenAI) | Indexar o acervo localmente levaria dias; com a OpenAI, custo único de ~US$ 8 e só textos públicos. O PDF do usuário continua local | commit `4b1d8cf` |
| set/2026 | Banco vetorial | ChromaDB → **Qdrant** | O Chroma carregava o HNSW inteiro em RAM e travava com ~470 mil pontos. O Qdrant deixa os vetores em disco (mmap), o grafo em RAM e usa quantização int8 | commit `1fb6d8a`; `indexing/vector_store/qdrant_store.py` |
| — | BM25 | `rank_bm25` → **`bm25s`** com mmap | ~7 GB de dicts Python em RAM; com `bm25s`, o backend caiu para ~300 MB. Com o Qdrant, a busca caiu de 80–330 s para 3–5 s | `indexing/lexical/bm25_builder.py` |
| — | Acervo | TST (súmulas, OJs, acórdãos) → acórdãos dos **TRTs** via Falcão | O volume e a utilidade prática estão nos acórdãos regionais (a RFC previa os TRTs como melhoria futura). Como todos têm a mesma hierarquia, a ordenação por tipo de documento saiu | commit `d2a6abe` |
| out/2026 | Provimento | Regex → **classificador Jev** (resultado, recorrente, quem é favorecido) | A regex dizia se o recurso foi provido, não quem ganhou: 64,5% contra 96% de acerto | [design](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-10-20-provimento-jev-design.md), [conferência 3](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-10-25-provimento-jev-conferencia-3.md) |
| out/2026 | Avaliação | KPIs da RFC (RAGAS, Precision@K) → **conjunto-ouro julgado por pessoas + nDCG@10 com testes estatísticos** | A relevância jurídica precisa de julgamento humano; nDCG usa a nota graduada 0–3 | [design](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-10-17-harness-avaliacao-design.md) |
| nov/2026 | Ordenação final | Rerankers cross-encoder (FlashRank, gte, bge, monoPTT5) → **triagem por IA** | Os rerankers custavam 3–9 s em CPU e ordenavam pior do que a leitura da IA; a triagem roda em lotes e fica em cache | [design](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-17-triagem-ia-design.md) |
| nov/2026 | Filtros | Filtro por provimento e período → **filtro restrito** (dispositivos, NRs, Temas, SV, expressões, tribunal, fase) | Na busca por "dano moral coletivo" vinham decisões de dano moral individual; o advogado precisa poder **exigir** termos | [design](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-10-filtro-restrito-design.md), [continuação](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-13-filtros-normas-tribunal-fase-design.md) |
| nov/2026 | Pipeline de dados | Comandos manuais na máquina local → **Dagster na VPS** | A ordem e a retomada das etapas ficam com o orquestrador, e a VPS vira a fonte da verdade do acervo | [design](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-12-pipeline-dagster-design.md) |
| nov/2026 | Qualidade e observabilidade | — → **SonarCloud + Prometheus/Grafana/Loki** | Núcleo comum de engenharia do Portfólio | [design 1](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-21-sonarcloud-observabilidade-design.md), [design 2](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-21-observabilidade-saude-logs-design.md) |
| nov/2026 | Deploy contínuo | Job do GitHub Actions entrando na VPS por SSH → **runner self-hosted na VPS** | Deploy por SSH/FTP é "Não Usar" no Portfólio Directions; o runner busca o job por HTTPS, sem SSH de entrada nem chave no GitHub | [[Infraestrutura e Deploy|Infraestrutura-e-Deploy]] |
| nov/2026 | Contêiner do Dagster | root → **usuário sem privilégios** | Princípio do menor privilégio (apontado pelo SonarCloud) | PR [#44](https://github.com/ViniciusZnt/JuriSight/pull/44) |
| nov/2026 | Fonte do front | Google Fonts no build → **fonte servida do repositório** | O build quebrava quando o download da fonte falhava no CI | PR [#43](https://github.com/ViniciusZnt/JuriSight/pull/43) |

## Decisões de produto registradas nos designs

- **Revisão antes da busca:** a IA extrai a estrutura argumentativa, mas o advogado corrige antes de buscar ([prévia da busca](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-17-previa-busca-design.md)).
- **Campos removidos quando não serviam à busca:** setor, função e "a empresa sabia?" ([design](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-13-remove-campos-sem-uso-design.md)).
- **Guia de uso e cor por tipo de busca**, para quem nunca usou ([design](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-13-guia-de-uso-design.md)).
- **Autenticação:** decisões em [`auth/DESIGN.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/auth/DESIGN.md) ([[Segurança, Ética e LGPD|Segurança-Ética-e-LGPD]]).
