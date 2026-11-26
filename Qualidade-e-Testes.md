# Qualidade e Testes

## Testes automatizados

| | Backend | Frontend |
|---|---|---|
| Ferramenta | pytest + pytest-cov | Jest + React Testing Library |
| Tamanho | ~650 testes em 50 arquivos ([`tests/`](https://github.com/ViniciusZnt/JuriSight/tree/main/tests)) | ~360 testes em 45 arquivos ([`frontend/src/__tests__/`](https://github.com/ViniciusZnt/JuriSight/tree/main/frontend/src/__tests__)) |
| Quando rodam | Em todo PR e push (CI) | Em todo PR e push (CI) |

Os testes exercitam regra de negócio, não só percentual. Alguns exemplos:

- **Busca:** fusão RRF e empates (`test_hybrid_search.py`), montagem das consultas a partir da estrutura (`test_query_builder.py`), pipeline com filtro restrito e faixa livre (`test_pipeline.py`).
- **IA:** schema e validação da extração (`test_query_enrichment.py`), triagem em lotes com cache e falha da OpenAI (`test_triagem.py`), resposta que só cita decisões do resultado (`test_resposta.py`), classificador do provimento e corte de confiança (`test_provimento_jev*.py`).
- **Avaliação:** nDCG, MRR, Recall e consenso entre avaliadores (`test_avaliacao_metricas.py`, `test_avaliacao_consenso.py`), planilhas de julgamento (`test_avaliacao_planilha_julgamento.py`).
- **Filtros jurídicos:** reconhecimento de dispositivos legais, NRs, Temas e Súmulas Vinculantes no texto (`test_filtros_dispositivos.py`); expressões obrigatórias sem acento nem plural (`test_filtros_expressoes.py`); fase pela classe processual (`test_filtros_fases.py`).
- **Segurança:** hash Argon2id e rehash, JWT, cookie httpOnly, tempo igual para e-mail inexistente (`test_auth*.py`); limite diário (`test_uso_diario.py`); STARTTLS no envio de e-mail (`test_envio_email.py`).
- **Frontend:** fluxos completos da tela inicial (PDF sem texto, arquivo grande, erro da API), detalhe da decisão, revisão com filtro restrito, triagem progressiva nos resultados, sessão e rotas protegidas.

**Isolamento:** OpenAI, Ollama, Qdrant e Postgres entram como fakes ([`tests/fakes.py`](https://github.com/ViniciusZnt/JuriSight/blob/main/tests/fakes.py)). Nenhum teste precisa de chave de API. Os testes de integração com o banco real (`*_integration.py`) são pulados sem `DATABASE_URL`.

**Algoritmos sensíveis** são validados também contra a versão anterior. Ao reescrever expressões regulares para eliminar *backtracking* super-linear, as versões nova e antiga foram comparadas em 300 mil textos gerados, sem nenhuma divergência (PR [#40](https://github.com/ViniciusZnt/JuriSight/pull/40)).

## Análise estática (SonarCloud)

[Painel do projeto](https://sonarcloud.io/project/overview?id=ViniciusZnt_JuriSight), analisado em todo PR e push pela CI.

| Medida | Situação |
|---|---|
| Quality Gate | **Aprovado** |
| Bugs / vulnerabilidades / code smells | 0 / 0 / 0 |
| Notas de confiabilidade, segurança e manutenibilidade | A / A / A |
| Duplicação | 0,3% |
| Cobertura | 80,5% (backend + frontend) |

## Boas práticas

- **Estrutura em camadas:** `auth/` e `conversations/` não conhecem HTTP; só `query/api/` conhece FastAPI. O front separa `components/` (UI) de `lib/` (estado, API, regras).
- **Lint e tipos:** ESLint e TypeScript estrito no front; checagem de tipos no build de produção.
- **Dependências travadas:** `uv.lock` e `pnpm-lock.yaml`, instaladas com `--frozen`.
- **Histórico:** mais de 400 commits com mensagens descritivas, PRs por funcionalidade e um design antes de cada mudança relevante ([[Decisões Técnicas|Decisões-Técnicas]]).
