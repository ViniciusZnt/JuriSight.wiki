# Observabilidade

Tudo sobe junto com a aplicação no `docker-compose.prod.yml`, com configuração versionada em [`deploy/`](https://github.com/ViniciusZnt/JuriSight/tree/main/deploy) (Prometheus, blackbox, Loki, Alloy e o painel do Grafana provisionado).

| Ferramenta | O que coleta |
|---|---|
| **Prometheus** | Métricas a cada 15 s, guardadas por 15 dias |
| `/metrics` da API (`prometheus-fastapi-instrumentator`) | Pedidos por rota, códigos de status, latência |
| **blackbox-exporter** | Saúde de `site`, `api`, `qdrant`, `ollama`, `dagster` e `postgres` ("no ar" / "fora do ar") e tempo de resposta |
| **node-exporter** | CPU, RAM e disco da VPS |
| **cAdvisor** | CPU e RAM de cada contêiner |
| Qdrant e Caddy | Métricas nativas: pedidos e latência do Qdrant, requisições do Caddy por status |
| **Loki + Alloy** | Logs de todos os contêineres, guardados por 15 dias, com filtro por serviço |
| **Grafana** | Painel "JuriSight", já configurado |

## O painel "JuriSight"

- Pedidos por minuto e erros 4xx/5xx por rota.
- Latência p50 e p95 de `/enrich`, `/query`, `/triagem` e `/resposta`.
- Serviços no ar (verde/vermelho) e tempo de resposta de cada um.
- Qdrant, Caddy, contêineres, máquina.
- Logs de todos os serviços.

## Acesso e segurança

- O Grafana escuta só em `127.0.0.1` da VPS e abre por túnel SSH de administração. Login com a senha definida no `.env`.
- `/api/metrics` é bloqueado no Caddy: as métricas não são públicas.
- Alloy e cAdvisor leem o socket do Docker só para leitura e não publicam porta.

Designs: [SonarCloud + observabilidade](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-21-sonarcloud-observabilidade-design.md) · [saúde, logs, contêineres](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-21-observabilidade-saude-logs-design.md).
