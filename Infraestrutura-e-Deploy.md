# Infraestrutura e Deploy

Runbook completo, com comandos: [`docs/deploy/2026-11-01-deploy-vps.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/deploy/2026-11-01-deploy-vps.md).

## Ambiente de produção

![C4 Implantação](images/c4/C4-Implantacao.png)


- **Servidor:** VPS na MagnoHost (6 vCPU Ryzen 9 9950X, 16 GB de RAM, 160 GB NVMe), com Ubuntu e Docker.
- **Endereço:** https://jurisight.16-5-6-82.sslip.io (HTTPS com certificado Let's Encrypt emitido e renovado automaticamente pelo Caddy, com HSTS).
- **Orquestração:** Docker Compose ([`docker-compose.prod.yml`](https://github.com/ViniciusZnt/JuriSight/blob/main/docker-compose.prod.yml)).

```
Internet ──443/80──> Caddy (HTTPS automático)
                       ├── /api/* ──> api  (FastAPI)
                       └── /*     ──> web  (Next.js standalone)
Rede interna do Docker, sem porta pública:
  api, dagster ──> postgres · qdrant · ollama
  observabilidade ──> métricas e logs de todos os contêineres
```

| Serviço | Imagem / build | Papel |
|---|---|---|
| `caddy` | `caddy:2.10` | Proxy reverso, HTTPS, bloqueio de `/api/metrics` |
| `web` | `frontend/Dockerfile` | Next.js em modo standalone, rodando como usuário sem privilégios |
| `api` | `Dockerfile` (estágio `api`) | FastAPI |
| `dagster` | `Dockerfile` (estágio `dagster`) | Pipeline de dados, com Chromium para a coleta; usuário sem privilégios |
| `postgres` | `postgres:16-alpine` | Fonte da verdade |
| `qdrant` | `qdrant/qdrant:v1.19.1` | Banco vetorial |
| `ollama` | `ollama/ollama` | Llama 3.2 3B local |
| observabilidade | Prometheus, Grafana, Loki, Alloy, blackbox, cAdvisor, node-exporter | [[Observabilidade]] |

**Só o Caddy publica portas para fora.** Bancos, Ollama, Dagster e Grafana ficam na rede interna, e as interfaces administrativas (Dagster, Grafana) só abrem por túnel.

## CI/CD (GitHub Actions)

Workflow: [`.github/workflows/ci.yml`](https://github.com/ViniciusZnt/JuriSight/blob/main/.github/workflows/ci.yml).

```mermaid
flowchart LR
    pr["PR ou push"] --> be["backend<br/>uv sync --frozen --no-build<br/>pytest + cobertura"]
    pr --> fe["frontend<br/>pnpm install --frozen-lockfile<br/>jest + cobertura + next build"]
    be & fe --> sonar["sonar<br/>SonarCloud + Quality Gate"]
    be & fe -->|"só push na main"| deploy["deploy<br/>runner self-hosted na VPS<br/>deploy/atualizar.sh"]
```

- **CI:** em todo PR e push, backend e frontend são testados e o front é compilado para produção. A cobertura dos dois vai para o SonarCloud ([[Qualidade e Testes|Qualidade-e-Testes]]).
- **CD:** em push na `main`, com os testes verdes, o job `deploy` roda num **runner self-hosted do GitHub Actions instalado na VPS**. O runner busca o job no GitHub por HTTPS: **não há SSH de entrada para o deploy** e **nenhuma chave da VPS fica no GitHub**. O job executa [`deploy/atualizar.sh`](https://github.com/ViniciusZnt/JuriSight/blob/main/deploy/atualizar.sh): `git pull`, `docker compose up -d --build`, reinício dos serviços com configuração montada e limpeza de imagens.
- **Segurança do runner:** o repositório é público, então workflows vindos de forks de colaboradores externos exigem aprovação manual, e o job de deploy só roda em push na `main`. A instalação é feita por [`deploy/instalar-runner.sh`](https://github.com/ViniciusZnt/JuriSight/blob/main/deploy/instalar-runner.sh) (versão fixa, conferida por SHA-256).
- **Rastreabilidade:** o job usa o environment `producao`, então cada deploy aparece na aba *Environments* do GitHub, ligado ao commit.
- **Cadeia de suprimentos:** actions de terceiros fixadas por SHA de commit; dependências instaladas só a partir dos lockfiles (`uv.lock`, `pnpm-lock.yaml`) e só como pacotes prontos (`--no-build`).

## Pipeline de dados (Dagster)

| Job | O que faz |
|---|---|
| `full` | coleta → índices (Qdrant + BM25, incremental) → preparo dos filtros |
| `coleta`, `indexacao`, `so_filtros` | cada etapa isolada |
| `jev` | classifica o provimento → aplica (confiança ≥ 0,8) → sincroniza Qdrant e BM25 |

Um run por vez (fila). A gravação do BM25 é atômica (troca de arquivos por `os.replace`), para não derrubar uma busca em andamento.

## Backup e recuperação

- `deploy/backup.sh`: `pg_dump` diário, guardado por 7 dias, mais o backup da VM pela MagnoHost (fora da VPS). Procedimento de restauração em [`docs/Backup_Indices.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/Backup_Indices.md).
- Volta atrás de um deploy: `git checkout <commit anterior>` e `docker compose up -d --build`; os dados ficam nos volumes.

## Camadas de proteção

| Camada | O que faz |
|---|---|
| Rede do provedor | Anti-DDoS |
| Firewall (`ufw`) | Só 22, 80 e 443 abertas |
| SSH (administração) | Só chave, sem senha, sem login de root, fail2ban |
| Docker | Bancos e LLM sem porta pública |
| HTTPS | Let's Encrypt automático, HSTS |
| Segredos | `.env` só no servidor, com permissão 600; nada de segredo no repositório |
| Contêineres | `web` e `dagster` rodam sem root |
| Sistema | `unattended-upgrades` para correções de segurança |
