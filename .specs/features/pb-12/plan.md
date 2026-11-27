# PB-12 — Consultar e encerrar sessão

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

O administrador precisa verificar se continua autenticado e invalidar a sessão ao sair; sessões expiradas não podem manter acesso.

## Shape

Reutilizar a sessão de PB-11, a API de PB-06 e CSRF de PB-13 para logout. Validação, invalidação e limpeza são verificadas por testes de integração.

1. `Session routes` (new) recebem cookie e, para logout, token CSRF.
2. `Session service` (new) valida hash e expiração ou invalida a sessão.
3. `Session repository` (new) consulta/remove registros e `Session routes` (new) devolve identidade ou 204.

```mermaid
flowchart LR
 A["1. Session routes (new)"] --> B["2. Session service (new)"] --> C["3. Session repository (new)"] --> D["3. Session routes (new)"]
```

**Changes underneath:** lê e remove sessões criadas no PB-11; o painel PB-19 consumirá as rotas.

```mermaid
erDiagram
 ADMIN_USERS ||--o{ ADMIN_SESSIONS : possui
```

New: nothing - usa dados criados em PB-11.

## Surface

| Route | In | Out | Status | Who |
| --- | --- | --- | --- | --- |
| `GET /api/v1/auth/me` | cookie | `data.id`, `data.email` ou erro | 200, 401 | administrador com sessão válida; 401 sem sessão válida |
| `POST /api/v1/auth/logout` | cookie, CSRF | sem corpo; remove cookie | 204, 403 | anyone com CSRF válido; 403 se origem/token inválidos |

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Sessão e logout | `/auth/me` com identidade básica; logout invalida sessão e responde 204 | Deixar sessão ativa após sair permitiria reutilização. |

## Criteria

### S1: Verificar e encerrar sessão (P1)

**Acceptance Criteria**

1. WHEN GET me receber sessão válida THEN a API SHALL responder 200 com id e e-mail do administrador, sem hash ou token.
2. IF a sessão estiver ausente, inválida ou expirada THEN GET me SHALL responder 401 no envelope comum.
3. WHEN logout receber origem e CSRF válidos THEN a API SHALL invalidar a sessão se existir, remover o cookie usando os mesmos atributos relevantes e responder 204 sem corpo.
4. IF origem ou CSRF forem inválidos THEN logout SHALL responder 403 sem invalidar sessão.
5. WHEN a tarefa periódica executar THEN o sistema SHALL remover sessões com `expires_at` anterior ou igual ao horário UTC atual; execução a cada 1 hora na instância inicial.
6. The testes SHALL cobrir logout repetido com CSRF válido, cookie inválido, expiração no limite e limpeza sem remover sessões ativas.

## Out of scope

| Excluded | Why |
| --- | --- |
| Tela de login e saída | PB-19. |
| Criar sessão e proteção CSRF | PB-11 e PB-13. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Limpeza e logout | limpeza horária; logout idempotente com CSRF válido | user delegated; reduz acúmulo e preserva contrato 204. | y |

**Open questions:** blocks go-live - Confirmar origem real e execução da limpeza no ambiente escolhido.

## Differences from the source

None - não há captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-12; `PRD.md` §§10–12 e 15.
- .specs/features/pb-12/request.md — pedido do usuário.
