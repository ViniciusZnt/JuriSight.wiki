# Arquitetura

Diagramas C4 do sistema **como está hoje**, feitos a partir do código e do `docker-compose.prod.yml`. Os diagramas PlantUML originais da proposta, em [`docs/Diagramas`](https://github.com/ViniciusZnt/JuriSight/tree/main/docs/Diagramas), mostram a arquitetura da RFC (com ChromaDB e sem Dagster) e ficam como histórico. O que mudou e por quê está em [[Decisões Técnicas|Decisões-Técnicas]].

## Nível 1: contexto

```mermaid
flowchart LR
    adv(["👤 Advogado / assistente jurídico"])
    js["<b>JuriSight</b><br/>pesquisa contextual de<br/>jurisprudência trabalhista"]
    tst[("Portal de jurisprudência do TST<br/>(Falcão) — acórdãos públicos")]
    openai["OpenAI<br/>embeddings, triagem, resposta"]
    jev["Typesafe (Jev)<br/>classificação do provimento"]
    smtp["Servidor SMTP<br/>e-mail de redefinição de senha"]

    adv -- "PDF do caso e/ou tese;<br/>recebe acórdãos ordenados" --> js
    js -- "coleta (requests, delay adaptativo)" --> tst
    js -- "embeddings, triagem e resposta<br/>(nunca o PDF)" --> openai
    js -- "resultado, recorrente e<br/>quem é favorecido" --> jev
    js -- "link de redefinição" --> smtp
```

## Nível 2: containers (produção)

```mermaid
flowchart TB
    adv(["👤 Advogado"])
    subgraph vps["VPS (Docker Compose)"]
        caddy["<b>Caddy</b><br/>proxy reverso + HTTPS automático"]
        web["<b>web</b><br/>Next.js (standalone)"]
        api["<b>api</b><br/>FastAPI: enrich, query, triagem,<br/>resposta, auth, conversas"]
        dagster["<b>dagster</b><br/>pipeline de dados:<br/>coleta → índices → filtros → Jev"]
        pg[("<b>postgres</b><br/>fonte da verdade: acórdãos,<br/>contas, conversas, caches")]
        qd[("<b>qdrant</b><br/>2 coleções: trechos e ementas")]
        bm25[("<b>./data</b><br/>índice BM25 (mmap)")]
        ollama["<b>ollama</b><br/>Llama 3.2 3B local"]
        obs["<b>observabilidade</b><br/>Prometheus, Grafana, Loki, Alloy,<br/>blackbox, cAdvisor, node-exporter"]
        runner["<b>runner self-hosted</b><br/>GitHub Actions (CD)"]
    end
    gh["GitHub Actions"]
    openai["OpenAI"]
    tst[("Portal TST")]

    adv -- HTTPS --> caddy
    caddy -- "/" --> web
    caddy -- "/api" --> api
    api --> pg & qd & bm25 & ollama
    api -- "embeddings, triagem, resposta" --> openai
    dagster --> pg & qd & bm25
    dagster -- coleta --> tst
    obs -. métricas e logs .-> api & caddy & qd & pg
    runner -- "busca o job por HTTPS" --> gh
    runner -. "deploy/atualizar.sh<br/>(up -d --build)" .-> web & api & dagster
```

## Nível 3: componentes do backend (`api`)

```mermaid
flowchart LR
    subgraph rotas["query/api — rotas FastAPI"]
        enrich["POST /enrich"]
        query["POST /query, /query/livre"]
        triagem["POST /triagem"]
        resposta["POST /resposta"]
        doc["GET /document/{id}"]
        filtros["GET /filtros/*"]
        auth["/auth/*"]
        conv["/conversas/*"]
    end
    subgraph enr["query/enrichment"]
        pdf["pdf_extractor<br/>(pdfplumber, em memória)"]
        qe["query_enrichment<br/>(Ollama → EstruturaArgumentativa)"]
        qb["query_builder<br/>(consulta BM25 + frase semântica)"]
    end
    subgraph busca["query/search"]
        hs["hybrid_search<br/>BM25 + 2 coleções vetoriais → RRF (k=60)"]
        fr["query/filtros<br/>filtro restrito"]
        tri["triagem<br/>nota 0–3 por decisão + cache"]
        res["resposta<br/>texto curto citando #35;k + cache"]
        ret["doc_retriever<br/>(Postgres)"]
    end
    enrich --> pdf --> qe
    query --> qb --> hs
    query --> fr
    hs --> ret
    triagem --> tri
    resposta --> res
    doc --> ret
    auth --> authmod["auth/<br/>Argon2id, JWT em cookie httpOnly"]
    conv --> convmod["conversations/<br/>histórico com versões"]
```

## Organização do código

| Pasta | Responsabilidade |
|---|---|
| `scraper/` | Coleta no portal do TST, estado da coleta, classificação do provimento (regex e Jev) |
| `processing/` | SAC Chunking e embeddings Poly-Vector |
| `indexing/` | Qdrant, BM25 e a CLI de indexação |
| `query/` | Enriquecimento, busca, filtros e a API |
| `auth/`, `conversations/` | Contas e histórico de busca (sem dependência de HTTP; testáveis isoladamente) |
| `avaliacao/` | Harness de avaliação da busca ([[Avaliação e Validação|Avaliação-e-Validação]]) |
| `pipeline/` | Jobs do Dagster |
| `frontend/` | Next.js (App Router), React, Tailwind |
| `deploy/` | Caddy, Prometheus, Grafana, Loki, Alloy, scripts de deploy e backup |

## Modelo de dados (principal)

| Entidade | Onde | Conteúdo |
|---|---|---|
| `documentos` | Postgres | Acórdão completo: número, tribunal, turma, relator, datas, ementa, fundamentação, dispositivo, provimento, link original |
| `public.provimento_jev`, `public.provimento_correcao` | Postgres | Por acórdão: resultado do recurso, quem recorreu, a quem favorece, com probabilidades e a versão do modelo; e as correções enviadas pelos usuários |
| `chunks_completo`, `chunks_ementa` | Qdrant | Um ponto por trecho (com a ementa como prefixo, SAC) e um ponto pela ementa de cada acórdão, com um payload mínimo para filtrar |
| Índice BM25 | `./data/index` | Matriz esparsa dos trechos e o provimento de cada um |
| `auth.usuarios`, `public.conversas` | Postgres | Contas (hash Argon2id) e histórico de buscas com versões (só a estrutura revisada e os resultados) |
| `public.triagem_cache`, `public.resposta_cache`, `public.uso_diario` | Postgres | Nota de cada par tese × decisão e respostas geradas (para não pagar de novo) e o limite diário de uso |
