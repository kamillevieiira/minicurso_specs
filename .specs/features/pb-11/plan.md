# PB-11 — Autenticar e criar sessão administrativa

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Administradores precisam autenticar-se para gerir produtos; a API e o provisionamento dos itens anteriores ainda são planejados. Depois da entrega, um administrador provisionado poderá iniciar uma sessão sem expor sua senha ou o token armazenado.

## Shape

Reutilizar PB-06 (API), PB-07 (SQLite) e PB-10 (admin_users e hash); são dependências planejadas, não arquivos já existentes. Autenticação, limitação e persistência são verificadas por testes HTTP e de integração.

1. `Login route` (new) recebe e-mail, senha e proteção CSRF fornecida por PB-13.
2. `Login service` (new) normaliza o e-mail, limita tentativas e verifica o hash do administrador.
3. `Session repository` (new) cria sessão com token aleatório, hash e expiração; `Login route` (new) define cookie e responde.

```mermaid
flowchart LR
 A["1. Login route (new)"] --> B["2. Login service (new)"] --> C["3. Session repository (new)"] --> D["3. Login route (new)"]
```

**Changes underneath:** migração cria `admin_sessions`; leitores futuros PB-12–16 dependem da sessão. Não há dados anteriores conhecidos.

```mermaid
erDiagram
 ADMIN_USERS ||--o{ ADMIN_SESSIONS : possui
```

New: `admin_sessions` com FK para `admin_users`; token_hash único, apenas hash armazenado, datas UTC e expiração.

## Surface

| Route | In | Out | Status | Who |
| --- | --- | --- | --- | --- |
| `POST /api/v1/auth/login` | `email`, `password`, token CSRF | identidade básica em `data` e cookie de sessão; erro comum | 200, 400, 401, 403, 429 | anyone; 403 se CSRF/origem inválidos. |

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Sessão persistida | `admin_sessions(id, admin_user_id, token_hash, expires_at, created_at)`; FK íntegra; hash único | Guardar token em texto expõe sessões após vazamento do banco. |
| Cookie e identidade | `HttpOnly; SameSite=Lax; Secure` em produção; token não aparece no JSON | Token acessível por script amplia exposição. |

## Criteria

### S1: Autenticar administrador e criar sessão (P1)

**Acceptance Criteria**

1. WHEN login válido com CSRF válido for recebido THEN a API SHALL responder 200 com identidade básica e cookie de sessão.
2. IF e-mail ou senha estiver ausente ou possuir tipo inválido THEN a API SHALL responder 400 no envelope comum.
3. IF credencial estiver incorreta THEN a API SHALL responder 401 com mensagem genérica igual para usuário inexistente e senha incorreta.
4. WHEN exceder 5 tentativas malsucedidas por combinação de IP e e-mail normalizado em 15 minutos THEN a API SHALL responder 429 durante a janela; armazenamento e chave do limitador não SHALL conter senha ou token.
5. WHEN criar sessão THEN o servidor SHALL gerar token aleatório de pelo menos 32 bytes, guardar somente seu hash, vincular administrador e expirar em 8 horas UTC.
6. The cookie SHALL usar `HttpOnly`, `SameSite=Lax` e `Secure` em produção; a API e logs SHALL não expor senhas, hashes, cookies ou tokens.
7. IF origem ou token CSRF forem inválidos THEN a API SHALL responder 403 sem criar sessão.
8. The testes SHALL cobrir credenciais válidas e inválidas, campos inválidos, limite, atributos do cookie, expiração e proteção CSRF.

## Out of scope

| Excluded | Why |
| --- | --- |
| Provisionar administrador | PB-10. |
| Consulta, saída e limpeza de sessão | PB-12. |
| Implementar bootstrap CSRF | PB-13; integração é obrigatória antes do uso. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Duração e limitação | 8 h; 5 falhas por IP + e-mail em 15 min; configuráveis | user delegated; equilíbrio inicial, ajustar ao ambiente. | y |
| Identidade | `{ "data": { "id": ..., "email": ... } }` | user delegated; evita expor dados internos. | y |

**Open questions:** blocks go-live - Origens reais e configuração de produção; PB-13 precisa proteger login antes de uso integrado.

## Differences from the source

None - não há captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-11; `PRD.md` §§10–12 e 15.
- .specs/features/pb-11/request.md — pedido do usuário.
