# Como Executar

Passo a passo completo no [README](https://github.com/ViniciusZnt/JuriSight#quick-start). Resumo:

## Pré-requisitos

Python 3.13 com [uv](https://docs.astral.sh/uv/), Node.js 20+ com pnpm, Docker, Ollama (ou o contêiner do compose) e uma chave da OpenAI com crédito, para os embeddings. No Windows, use WSL2.

## Local

```bash
git clone https://github.com/ViniciusZnt/JuriSight.git && cd JuriSight
uv sync                                   # dependências do backend
(cd frontend && pnpm install)             # dependências do frontend
cp .env.example .env                      # preencha OPENAI_API_KEY e JWT_SECRET_KEY (openssl rand -hex 32)
docker compose up -d                      # Postgres, Qdrant e Ollama

# Primeira vez: coletar e indexar
uv run python scraper/run.py               # coleta (retoma de onde parou)
uv run python indexing/run.py             # SAC Chunking + embeddings + Qdrant + BM25

./run.sh                                  # sobe infra, backend (:8000) e frontend (:3000)
```

Abra http://localhost:3000, crie uma conta e faça uma busca. A documentação interativa da API fica em http://localhost:8000/docs.

## Testes

```bash
uv run pytest -q                          # backend
cd frontend && pnpm test                  # frontend
```

## Produção

`docker compose -f docker-compose.prod.yml up -d --build` na VPS, com o `.env` de produção. Depois disso, cada merge na `main` é publicado pelo CD ([[Infraestrutura e Deploy|Infraestrutura-e-Deploy]]).

## Avaliação da busca

```bash
uv run python -m avaliacao.construir              # monta o conjunto-ouro
uv run python -m avaliacao.benchmark rodar        # roda os sistemas S0, S1, S2 e S7
uv run python -m avaliacao.benchmark relatorio data/eval/runs/<data>_runs.json
```

Detalhes em [[Avaliação e Validação|Avaliação-e-Validação]].
