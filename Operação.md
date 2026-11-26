# Operação

Manual de quem mantém o JuriSight: coleta, indexação, filtro restrito, provimento com o Jev, pipeline no Dagster, observabilidade e backup. Para subir o projeto pela primeira vez, veja [[Como Executar|Como-Executar]]; para a infraestrutura, [[Infraestrutura e Deploy|Infraestrutura-e-Deploy]].

## Coleta

O scraper detecta o último dia já coletado no banco e continua de onde parou. Com o banco vazio, começa em `2023-01-01`. O progresso fica no Postgres (tabela `scraper_state`, por coleção) a cada página.

```bash
uv run python scraper/run.py                                   # continua do banco
uv run python scraper/run.py --from 2024-01-01 --to 2024-06-30 # período específico
uv run python scraper/run.py --colecao sumulas                 # acordaos · sumulas · ojs · precedentes
```

Se for interrompido, é só rodar de novo.

## Indexação (SAC Chunking + Poly-Vector + BM25)

Lê os documentos do Postgres, gera os trechos e os embeddings (OpenAI) e popula o Qdrant e o índice BM25. Roda depois da coleta e precisa da `OPENAI_API_KEY`. A carga completa leva de 4 a 5 h e é retomável: sem `--reset`, o delta pula o que já está no Qdrant.

```bash
uv run python indexing/run.py --reset --limit 100                     # teste rápido (100 docs)
nohup uv run python indexing/run.py --reset > indexing.log 2>&1 &     # carga completa
uv run python indexing/run.py                                         # retomar
```

Depois de reindexar, reinicie a API para ela recarregar o BM25: `docker compose -f docker-compose.prod.yml restart api`.

## Filtro restrito: preparo

Os dispositivos (incluindo NR, Tema e Súmula Vinculante) e o índice de texto saem de tabelas que precisam ser preparadas antes do primeiro uso. Prepare de novo quando entrarem decisões novas.

```bash
uv run python -m query.filtros.preparar                                                              # local
docker compose -f docker-compose.prod.yml exec api uv run --no-sync python -m query.filtros.preparar  # produção
```

- **Em produção, rode fora do horário de uso.** O preparo refaz os dispositivos com `TRUNCATE`, e o autocompletar, as contagens e a busca com filtro esperam ele terminar. Sem o preparo, o filtro responde 503.
- **Disco:** confira o `df -h` antes. O índice de texto e as tabelas de dispositivos ocupam centenas de MB.
- **Texto indexado:** só letras sem acento e números. Hífen e pontuação viram espaço, e o ponto entre dígitos sai: "auxílio-doença" casa "auxilio doença", e "Lei 13.467" casa "Lei 13467". Se essa forma mudar (`_VERSAO_TEXTO` em `query/filtros/preparar.py`), o próximo preparo refaz o índice de texto sozinho.
- **Códigos do acervo:** o art. 59-B da CLT é gravado como `b_art_59_clt` e aparece como "CLT art. 59, b". Escolher "CLT art. 59" traz também quem cita só o 59-B.
- **Listas no texto:** "Temas 1046 e 725" e "NRs 15 e 16" só são lidas depois da palavra no plural. Súmula Vinculante só é reconhecida quando o texto diz "vinculante" ou "SV" colado ao número.
- **Testes:** `tests/test_filtros_store_integration.py` só lê o banco já preparado. O teste que roda o preparo (e reescreve as tabelas) só roda com `JURISIGHT_TESTAR_PREPARO=1`.

## Provimento com o Jev

Usa `TYPESAFE_API_KEY` e `TYPESAFE_MODEL`, em versão fixa (padrão `jev-1.13.0`; um modelo terminado em `-latest` é recusado), e precisa do Postgres no ar. Os comandos, na ordem de uso:

```bash
# 1. Classifica os pendentes (mostra a estimativa e pede confirmação)
uv run python -m scraper.provimento_jev_cli classificar [--limite N] [--lote 500] [--max-workers 8] [--sim]
# 2. Mostra o que mudaria; só grava em documentos.provimento com --confirmar
uv run python -m scraper.provimento_jev_cli aplicar [--confianca-min 0.8] [--confirmar]
# 3. Leva documentos.provimento ao Qdrant e ao BM25
uv run python -m scraper.provimento_jev_cli sincronizar [--lote 1000] [--so-bm25 | --so-qdrant]
```

- **Custo:** ~1.600 tokens por acórdão, cerca de 110 M tokens para o acervo inteiro. O `classificar` imprime a estimativa e pede `s/N`; `--sim` pula a pergunta.
- **Retomável:** o `classificar` pode ser interrompido (Ctrl-C) e rodado de novo. Ele só classifica o que ainda não tem linha com o mesmo modelo e as mesmas perguntas.
- **`aplicar`:** sem `--confirmar`, só imprime as transições (`ATUAL → NOVO: n`) e quantas ficaram abaixo da confiança mínima. Com `--confirmar`, grava onde a confiança atinge o limite e o valor muda.
- **Voltar à regex:** `uv run python utils/reclassify.py` recalcula a coluna a partir do texto.
- **Validação:** três conferências cegas ([[Avaliação e Validação|Avaliação-e-Validação]]).

## Pipeline no Dagster (produção)

A UI não é pública: fica em `127.0.0.1:3000` da VPS e abre por túnel.

```bash
ssh -L 3001:localhost:3000 deploy@IP   # depois abra http://localhost:3001
```

| Job | O que faz |
|---|---|
| `full` | `acervo` (coleta) → `indices` (Qdrant + BM25, sem reset) → `filtros` |
| `coleta` / `indexacao` / `so_filtros` | cada etapa isolada |
| `jev` | classificar → aplicar → sincronizar o provimento |

- **Datas da coleta:** na config do `acervo` (`data_inicio`, `data_fim`, em `AAAA-MM-DD`; `colecao`, padrão `acordaos`). Em branco, a coleta continua do banco.
- **Jev:** `limite` é o máximo de acórdãos por run (padrão 500; `0` = sem limite). Grava acima de `confianca_min` (0,8) e sincroniza Qdrant e BM25.
- **Depois do `full`:** `docker compose -f docker-compose.prod.yml restart api`, para recarregar o BM25.
- **Fila:** um run por vez; os disparados durante outro ficam na fila.

## Observabilidade (produção)

O Grafana só escuta em `127.0.0.1:3001` da VPS:

```bash
ssh -L 3001:localhost:3001 deploy@IP    # depois abra http://localhost:3001
```

Entre com o usuário `admin` e a senha `GRAFANA_ADMIN_PASSWORD` do `.env`. Essa senha só vale na criação do volume do Grafana; para trocar depois:

```bash
docker compose -f docker-compose.prod.yml exec grafana grafana cli admin reset-admin-password '<nova>'
```

O que cada painel mostra está em [[Observabilidade]].

## Avaliação da busca

```bash
uv run python -m avaliacao.construir                                   # monta o conjunto-ouro
uv run python -m avaliacao.benchmark rodar                             # roda S0, S1, S2 e S7
uv run python -m avaliacao.benchmark relatorio data/eval/runs/<data>_runs.json
```

Manual completo (planilhas de julgamento, adjudicação, leitura do relatório): [`docs/avaliacao/README.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/avaliacao/README.md).

## Backup e atualização

- **Backup:** `deploy/backup.sh` faz um `pg_dump` diário, guardado por 7 dias. Os índices são restaurados conforme [`docs/Backup_Indices.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/Backup_Indices.md).
- **Atualizar à mão** (o deploy automático já faz isso): `/opt/jurisight/deploy/atualizar.sh`, como o usuário `deploy`.
- **Voltar atrás:** na VPS, `git checkout <commit anterior>` e `docker compose -f docker-compose.prod.yml up -d --build`. Os dados ficam nos volumes.

## Ollama local: nativo ou Docker

O Ollama roda só o LLM do enriquecimento (`llama3.2:3b`); os embeddings vêm da OpenAI. Escolha **uma** das formas, porque as duas usam a porta 11434:

```bash
ollama pull llama3.2:3b                                     # nativo
docker compose up -d ollama && docker compose exec ollama ollama pull llama3.2:3b   # Docker
curl -s http://localhost:11434/api/tags                     # confere se responde
```

"`address already in use`" no `ollama serve` quer dizer que o servidor já está rodando. Para usar o Docker tendo o nativo instalado, pare o nativo antes: `sudo systemctl stop ollama`.
