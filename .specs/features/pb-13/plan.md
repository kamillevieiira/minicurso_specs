# PB-13 — Proteger alterações contra CSRF

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Cookies enviados automaticamente podem permitir login ou alterações iniciadas por origem indevida; o PRD exige validação de origem e token também no login.

## Shape

Reutilizar Express e configurações de PB-06 e sessões de PB-11. O mecanismo também cria uma pré-sessão anônima antes do login; origem, token, expiração e escopo são testados por HTTP.

1. `CSRF bootstrap route` (new) cria pré-sessão aleatória em `CSRF store` (new), define cookie opaco HttpOnly e entrega token no JSON.
2. `CSRF middleware` (new) valida origem exata, cookie e token recebido no cabeçalho para login e alterações; para sessão autenticada, associa o token à sessão ativa.
3. `Protected route` (new) executa somente após validação; login encerra pré-sessão e emite novo token vinculado à sessão, entregue por novo bootstrap.

```mermaid
flowchart LR
 A["1. CSRF bootstrap route (new)"] --> B["1. CSRF store (new)"] --> C["2. CSRF middleware (new)"] --> D["3. Protected route (new)"]
```

**Changes underneath:** cria registros temporários para pré-sessão e vínculo de token à sessão; PB-11, PB-12 e PB-15–17 validam a proteção.

```mermaid
erDiagram
 ADMIN_SESSIONS ||--o| CSRF_TOKEN : vincula
 CSRF_PRESESSIONS ||--|| CSRF_TOKEN : vincula
```

New: pré-sessões e hashes de tokens CSRF temporários; identificação por cookie opaco, sem segredo em logs.

## Surface

| Route | In | Out | Status | Who |
| --- | --- | --- | --- | --- |
| `GET /api/v1/auth/csrf` | cookie de sessão ou pré-sessão | `data.csrfToken` e cookie de pré-sessão quando anônimo | 200, 403 | anyone; origem explicitamente não permitida 403 |
| `POST /api/v1/auth/login` | origem, cookie de pré-sessão, `X-CSRF-Token` | sessão ou erro | 200, 400, 401, 403, 429 | anyone; origem/token inválido 403 |

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Bootstrap pré-login | `GET /api/v1/auth/csrf` retorna token e cookie de pré-sessão; `X-CSRF-Token` nas alterações | Exigir sessão autenticada para obter token deixaria login sem proteção. |
| Origem e vínculo | comparação exata com origens configuradas, token vinculado a pré-sessão ou sessão, nunca apenas cookie livre | Aceitar origem arbitrária ou token não vinculado permite requisição forjada. |

## Criteria

### S1: Proteger login e alterações com token e origem (P1)

**Acceptance Criteria**

1. WHEN cliente solicitar bootstrap sem sessão e a origem estiver ausente ou for permitida THEN a API SHALL retornar 200 com token aleatório, `Cache-Control: no-store` e cookie opaco HttpOnly de pré-sessão com `SameSite=Lax` e `Secure` em produção; origem explicitamente não permitida recebe 403 e CORS não autoriza sua leitura.
2. WHEN cliente enviar login com a pré-sessão, token correspondente e origem permitida THEN o middleware SHALL permitir que PB-11 avalie as credenciais.
3. IF uma requisição mutável tiver origem ausente ou fora da lista explícita, ou cookie/token ausente, incorreto, expirado ou vinculado a outra sessão THEN a API SHALL responder 403 no envelope comum antes de qualquer alteração.
4. WHEN login for concluído THEN a API SHALL invalidar a pré-sessão e exigir novo token vinculado à sessão autenticada para logout e alterações.
5. The pré-sessões SHALL expirar em 15 minutos e ser removidas periodicamente; sessões e tokens CSRF SHALL não aparecer em logs.
6. The testes SHALL cobrir bootstrap anônimo, login, token cruzado, expiração, origem não permitida, logout e alterações; solicitação válida SHALL prosseguir e inválida SHALL não alterar dados.

## Out of scope

| Excluded | Why |
| --- | --- |
| Regras de credenciais ou produto | PB-11 e PB-15–17. |
| Habilitar origem de produção sem definição | Depende da hospedagem e das origens reais. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Mecanismo | token sincronizador em pré-sessão e sessão, duração anônima 15 min | user delegated; viabiliza proteção do login sem pressupor autenticação. | y |

**Open questions:** blocks go-live - Origem real, persistência e operação de limpeza no ambiente escolhido; integração coordenada com PB-11 e PB-12.

## Differences from the source

None - não há captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-13; `PRD.md` §§11–12.
- .specs/features/pb-13/request.md — pedido do usuário.
