# Avaliação e Validação

Duas partes de IA têm medição própria: a **ordenação da busca** (conjunto-ouro + benchmark) e a **classificação do provimento** (conferência cega contra a regex anterior). Manual completo em [`docs/avaliacao/README.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/avaliacao/README.md); código em [`avaliacao/`](https://github.com/ViniciusZnt/JuriSight/tree/main/avaliacao).

## 1. Busca: conjunto-ouro e benchmark

### Conjunto-ouro

- **Teses:** reais (escritas por advogados, a partir da planilha [`1-producao-de-teses.xlsx`](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/avaliacao/1-producao-de-teses.xlsx)) e sintéticas, divididas por tema em *dev* e *teste*, para não ajustar o sistema nas mesmas teses em que ele é medido.
- **Pool de candidatos por tese:** os 50 do híbrido mais o top-10 do BM25 e o top-10 do denso.
- **Julgamento humano:** cada par (tese × acórdão) vai, em planilhas embaralhadas e sem pista do sistema de origem, para **duas pessoas**, que dão:
  - **relevância de 0 a 3:** 0 = outro problema jurídico · 1 = mesmo ramo, outro pedido · 2 = mesmo pedido, fato decisivo diferente · 3 = "eu citaria na peça";
  - **stance:** fortalece, enfraquece ou neutro.
- **Divergências:** diferença de 1 ponto fica com a menor nota; 2 ou mais vai a um **adjudicador** numa segunda rodada. A concordância entre avaliadores é medida (kappa, alfa de Krippendorff, AC2).

### Sistemas comparados

| Sistema | O que é |
|---|---|
| S0 | Só BM25 |
| S1 | Só a busca densa (as duas coleções, com RRF) |
| S2 | Híbrido com RRF: os 50 candidatos do `/query` |
| S7 | S2 + triagem por IA: **o que a tela mostra** |

### Métricas e estatística

- **Principal:** nDCG@10 (ganho 2^nota − 1). Também MRR@10, P@5, P@10, Recall@10/20, MAP@10 (relevante = nota ≥ 2) e Judged@10.
- **Teto:** o nDCG@10 da melhor ordem possível dos 50 candidatos, que mostra quanto a ordenação ainda pode ganhar.
- **Comparação entre sistemas:** diferenças pareadas por tese, com **teste t pareado e correção de Holm**, Wilcoxon com Benjamini-Hochberg como checagem, e **IC95% por bootstrap** (10.000 reamostragens).
- **Reprodutibilidade:** sorteios com seed fixa (`AVALIACAO_SEED`), modelos de IA com temperatura 0 e versão fixa, e cache das notas da triagem, para a mesma run dar o mesmo resultado.

### Resultados

> **nDCG@10 por sistema: medição final pendente.** Os números entram aqui a partir do relatório `avaliacao.benchmark relatorio`, depois que os pares das posições 31 a 50 forem julgados e os pendentes de adjudicação forem zerados.

**Latência medida** (mediana / p95, em segundos, 5 teses, busca completa, sem GPU):

| Sistema | Latência |
|---|---|
| S0 (BM25) | 0,01 / 0,01 |
| S1 (denso) | 0,36 / 1,48 |
| S2 (híbrido) | 0,43 / 0,50 |
| S3 a S6 (rerankers cross-encoder: FlashRank, gte, bge, monoPTT5) | 3,14 a 8,83 / 3,62 a 15,48 |

**Decisão tomada com base nisso:** os rerankers custavam de 3 a 9 s por busca em CPU, e no uso real a leitura da IA acertava melhor quais decisões o advogado queria. Eles foram substituídos pela triagem por IA (S7), que roda em lotes, deixa a tela usável desde o primeiro lote e fica em cache ([design](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-11-17-triagem-ia-design.md)).

## 2. Classificação do provimento (Jev)

**Problema:** a regra antiga (regex sobre o dispositivo) dizia se o recurso foi provido, mas não **quem ganhou**. "Recurso negado" é vitória do trabalhador quando quem recorreu foi a empresa.

**Método:** três conferências cegas (50, 50 e 200 acórdãos sorteados). Os leitores do gabarito viam o mesmo trecho que o classificador recebe e não viam as respostas dele. Entre uma conferência e outra, as perguntas foram ajustadas nos erros encontrados, e cada versão das perguntas é identificada por um hash.

**Conferência 3** (acervo inteiro classificado, n = 200, [relatório](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/superpowers/specs/2026-10-25-provimento-jev-conferencia-3.md)):

| Medida | Todos (n=200) | Confiança do resultado ≥ 0,8 (n=180) |
|---|---|---|
| Provimento (4 classes): **Jev** | **96,0%** (IC95% 92–98) | **98,9%** (96–100) |
| Provimento (4 classes): regex anterior | 64,5% (58–71) | 66,1% |
| Quem recorreu | 91,0% (86–94) | 91,1% |
| A quem favorece | 74,0% (68–80) | 74,4% |

- Nos recursos parcialmente providos (~22% do acervo), o Jev acerta 91% e a regex, 7%.
- "A quem favorece" com confiança ≥ 0,9 chega a 96,4% (n = 84). Por isso a tela mostra a confiança, e abaixo do corte aparece "Incerto".
- O provimento só é gravado em `documentos.provimento` com confiança ≥ 0,8.

**Limitação declarada:** o gabarito das conferências não é de especialista jurídico. As correções que os advogados enviam pela tela (`provimento_correcao`) servem para ampliar a conferência com especialistas.

## 3. Garantias contra alucinação

- Os resultados são sempre documentos do índice, com número do processo e link original.
- A resposta gerada recebe só as ementas da busca e cita cada decisão como `#k`.
- A triagem só dá notas a decisões que já estão no resultado; ela não traz documentos novos.
