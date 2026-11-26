# Requisitos

Origem: RFC, seções 2 e 3 ([`docs/RFC 4.2.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/docs/RFC%204.2.md)). Onde a implementação foi além ou mudou o requisito, isso está indicado; o porquê está em [[Decisões Técnicas|Decisões-Técnicas]].

## Casos de uso

![Diagrama de casos de uso](images/casos-de-uso.png)

| UC | Caso de uso | Onde está |
|---|---|---|
| UC01 | Pesquisar jurisprudência com o PDF do caso | Tela inicial → `/enrich` → Revisão → `/query` |
| UC02 | Pesquisar pela intenção argumentativa, sem PDF | Tela inicial (só texto) |
| UC03 | Filtrar por período | Revisão de contexto e tela de resultados |
| UC04 | Revisar as entidades extraídas antes de buscar | Tela "Revisão de contexto" |
| UC05 | Filtrar por provimento | Revisão e cartões de resultado |
| UC06 | Ver o documento completo | Página `/decisao/{id}` |
| UC07 | Copiar a citação | Botões "Copiar ementa com citação" e "Copiar documento" |
| UC08 | Refinar a consulta | "Refinar consulta": cada refinamento vira uma nova versão (V1, V2…) da conversa |

**Fluxos de negócio completos em produção:** (1) PDF do caso → revisão → resultados → decisão; (2) só a tese em texto → revisão → resultados; (3) refinar uma busca e alternar entre versões; (4) busca com filtro restrito (normas, expressões, tribunal, fase); (5) conta: cadastro, login, perfil e redefinição de senha por e-mail; (6) salvar decisões e corrigir o provimento sugerido pela IA.

## Requisitos funcionais

| RF | Requisito |
|---|---|
| RF01 | Upload do PDF do caso como contexto principal |
| RF02 | Extração automática da estrutura argumentativa (do PDF ou do texto livre) com LLM e saída JSON validável |
| RF03 | Intenção argumentativa em texto livre |
| RF04 | Combinar PDF e intenção numa consulta enriquecida (*query enrichment*) |
| RF05 | Recuperar acórdãos alinhados ao contexto e à tese |
| RF06 | Exibir a fonte real de cada documento (número, tipo, data, relator, link), nunca um documento fictício |
| RF07 | Identificar visualmente o tipo e o peso de cada documento |
| RF08 | Filtrar por período |
| RF09 | Visualizar o documento completo |
| RF10 | Copiar a citação formatada |
| RF11 | Refinar a consulta e buscar de novo sem recomeçar |

**Além da RFC:** filtro restrito por dispositivos legais, NRs, Temas, Súmulas Vinculantes, expressões obrigatórias, tribunal e fase; triagem por IA que reordena os resultados; resposta curta gerada só com as decisões encontradas; histórico de conversas com versões; contas de usuário com limite diário de uso; guia de uso.

## Requisitos não funcionais

| RNF | Requisito | Como é atendido |
|---|---|---|
| RNF01 | Nunca gerar acórdão fictício | Os resultados vêm só do índice. A resposta gerada recebe apenas as ementas encontradas e cita cada uma pelo número (`#k`) |
| RNF02 | Resposta em menos de 30 s (meta 15 s) | Busca em 3 a 5 s; a triagem chega em lotes e a tela se reordena aos poucos |
| RNF03 | Confidencialidade dos documentos enviados | O PDF é processado só em memória. A extração da estrutura usa o LLM local (Ollama). Para a OpenAI vão apenas a estrutura revisada e as ementas públicas, nunca o PDF |
| RNF04 | Interface acessível a leigos em tecnologia | Fluxo guiado, guia de uso, revisão antes da busca |
| RNF05 | PDFs de qualquer tamanho | Sumarização hierárquica em blocos antes da extração (fluxo FA05) |

## Regras de negócio

- **RN01:** só documentos públicos, coletados da base oficial da Jurisprudência Nacional da Justiça do Trabalho (Falcão, `jurisprudencia.jt.jus.br`).
- **RN03 / RN06:** o documento enviado pelo usuário nunca é armazenado nem indexado. O que fica no histórico é a estrutura argumentativa já revisada e os resultados ([[Segurança, Ética e LGPD|Segurança-Ética-e-LGPD]]).
- **RN04:** toda decisão exibida tem número, tipo e link verificável.
- **RN05:** o provimento é calculado na ingestão. Começou com regras textuais (regex) e hoje vem do classificador Jev, que também diz quem recorreu e a quem a decisão favorece ([[Avaliação e Validação|Avaliação-e-Validação]]).

## Fluxos alternativos

| Fluxo | Situação | Comportamento |
|---|---|---|
| FA01 | Sem PDF | A estrutura é extraída só do texto da tese |
| FA02 | PDF sem texto (escaneado) | Aviso, com opção de reenviar ou seguir sem o PDF |
| FA03 | Nenhum resultado | Na Revisão, antes de buscar, a contagem avisa quando nenhuma decisão do acervo cumpre todos os filtros; a busca livre continua disponível |
| FA04 | Filtro restrito com poucos resultados | A busca livre fica disponível sob demanda, numa faixa separada |
| FA05 | PDF muito extenso | Modal "Documento extenso" enquanto o backend resume em blocos |

## Fora do escopo

Outras áreas do direito; tribunais superiores fora da Justiça do Trabalho; recomendação de estratégia jurídica; integração com sistemas de peticionamento (PJe, e-SAJ).
