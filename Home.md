# JuriSight

**Pesquisa contextual de jurisprudência trabalhista com IA.** O advogado informa o caso (PDF e/ou a tese que quer sustentar) e recebe acórdãos reais dos TRTs, ordenados pela relevância para *aquela* tese, cada um com fonte verificável.

| | |
|---|---|
| **Linha do Portfólio** | IA |
| **Autor** | Vinicius Gabriel Zanatta |
| **Aplicação em produção** | https://jurisight.16-5-6-82.sslip.io |
| **Repositório** | https://github.com/ViniciusZnt/JuriSight |
| **Proposta original (RFC)** | [`docs/RFC 4.2.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/RFC%204.2.md) e o [PDF assinado](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/RFC_JuriSight_Final_Assinado.pdf) |
| **Qualidade do código** | [SonarCloud](https://sonarcloud.io/project/overview?id=ViniciusZnt_JuriSight) |

## Em números

- **69.349 acórdãos** de 25 tribunais, coletados da base pública da Jurisprudência Nacional da Justiça do Trabalho (Falcão, `jurisprudencia.jt.jus.br`) (dados próprios, não um dataset pronto).
- **~470 mil pontos** no Qdrant, em duas coleções (um por trecho de acórdão e um pela ementa de cada acórdão), mais um índice BM25 de 0,7 GB.
- **Busca em 3 a 5 s** no acervo inteiro (era de 80 a 330 s na primeira versão; ver [[Decisões Técnicas|Decisões-Técnicas]]).
- **1º resultado relevante em 77% das teses** (23 de 30, nota ≥ 2, julgado por pessoa; ver [[Avaliação e Validação|Avaliação-e-Validação]]).
- **Classificador de provimento com 96% de acerto** contra 64,5% da regra por regex (n = 200; ver [[Avaliação e Validação|Avaliação-e-Validação]]).

## Navegação

| Página | O que tem |
|---|---|
| [[Problema e Objetivos|Problema-e-Objetivos]] | O problema, a evidência com usuária real, soluções existentes, objetivos e KPIs |
| [[Requisitos]] | Casos de uso, requisitos funcionais e não funcionais, regras de negócio, fluxos alternativos |
| [[Arquitetura]] | Diagramas C4 (contexto, containers, componentes) do sistema como está hoje |
| [[Pipeline de IA|Pipeline-de-IA]] | Dados → pré-processamento → modelos → busca híbrida → triagem por IA → resposta |
| [[Avaliação e Validação|Avaliação-e-Validação]] | Conjunto-ouro, P@1 julgado por pessoa, acerto do classificador, latência |
| [[Decisões Técnicas|Decisões-Técnicas]] | Registro de decisões (ADR) e evolução em relação à RFC |
| [[Infraestrutura e Deploy|Infraestrutura-e-Deploy]] | VPS, Docker Compose, HTTPS, CI/CD com runner self-hosted, Dagster, backup |
| [[Observabilidade]] | Prometheus, Grafana, Loki, saúde dos serviços |
| [[Qualidade e Testes|Qualidade-e-Testes]] | Testes automatizados, SonarCloud, Quality Gate |
| [[Segurança, Ética e LGPD|Segurança-Ética-e-LGPD]] | Autenticação, proteção de dados, uso responsável de IA |
| [[Como Executar|Como-Executar]] | Rodar localmente e em produção |
| [[Operação|Operação]] | Manual de manutenção: coleta, indexação, filtros, Jev, Dagster, Grafana, backup |
