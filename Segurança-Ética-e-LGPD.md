# Segurança, Ética e LGPD

## Dados usados pela IA

- **Acervo:** só decisões judiciais **públicas**, coletadas da base pública da Jurisprudência Nacional da Justiça do Trabalho (Falcão, `jurisprudencia.jt.jus.br`), com intervalo entre requisições (mínimo de 2 s, maior quando há erro) para não sobrecarregar a fonte.
- **Documento do cliente (PDF):** processado **só em memória**, nunca gravado em disco nem em banco, e lido pelo LLM **local** (Ollama). Não vai para nenhuma API externa.
- **O que vai para a OpenAI:** os textos públicos do acervo (para embeddings) e, na consulta, a estrutura argumentativa já revisada pelo advogado mais as ementas públicas do resultado. Nunca o PDF.
- **O que fica guardado:** a conta (e-mail, nome e, se a pessoa quiser, telefone, OAB e papel) e o histórico de buscas, que guarda só a estrutura revisada e os resultados, nunca o documento.

## LGPD

| Princípio | Como é aplicado |
|---|---|
| Finalidade e necessidade | O sistema guarda só o necessário para a conta e o histórico; o documento do caso é descartado ao fim do processamento |
| Minimização | A IA externa recebe a estrutura revisada, não o documento |
| Transparência | O advogado vê e corrige o que a IA extraiu antes de buscar |
| Segurança | Ver abaixo |

## Uso responsável de IA

- **Sem alucinação de fontes:** os resultados são sempre documentos reais do índice, com número do processo e link original; a resposta gerada só cita decisões do resultado ([[Avaliação e Validação|Avaliação-e-Validação]]).
- **A IA não decide pelo advogado:** a estrutura extraída é revisável, a triagem só reordena (as decisões de nota baixa ficam visíveis, recolhidas) e o provimento mostra a confiança, com "Incerto" abaixo do corte.
- **Correção humana:** o advogado pode corrigir o provimento sugerido; a correção fica registrada para conferência.
- **Limitações declaradas:** o acervo cobre ~69 mil acórdãos, quase todos de 2025, e o guia de uso diz isso a quem usa.

## Autenticação e sessão

Decisões em [`auth/DESIGN.md`](https://github.com/ViniciusZnt/JuriSight/blob/main/auth/DESIGN.md).

- **Senha:** Argon2id (recomendado pela OWASP), com rehash automático quando os parâmetros mudam.
- **Sessão:** JWT HS256 de 30 minutos, num cookie `HttpOnly`, `Secure` e `SameSite=Lax`. O token nunca fica acessível ao JavaScript da página.
- **Sem chave padrão:** sem `JWT_SECRET_KEY` no ambiente, a API não emite nem aceita tokens.
- **Contra enumeração de contas:** login com e-mail inexistente leva o mesmo tempo que senha errada.
- **Redefinição de senha** por link de uso único enviado por e-mail (SMTP com TLS).
- **Limite diário de uso** por conta e no total, para conter abuso e custo de IA.
- **Rotas protegidas:** tudo, exceto login, cadastro e redefinição de senha, exige sessão.

**Não implementado, por escopo:** verificação de e-mail, 2FA, bloqueio de tentativas de login (o custo do Argon2id é a única barreira à força bruta hoje), papéis de administrador e refresh token.

## Infraestrutura

HTTPS obrigatório com HSTS; só as portas 80 e 443 abertas para a aplicação; bancos sem porta pública; segredos só no servidor; contêineres sem root; deploy sem SSH; análise de segurança contínua no SonarCloud. Detalhes em [[Infraestrutura e Deploy|Infraestrutura-e-Deploy]].
