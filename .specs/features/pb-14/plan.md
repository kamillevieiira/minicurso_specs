# PB-14 — Listar e consultar produtos administrativos

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

O administrador precisa consultar rascunhos e produtos publicados com paginação; a API pública não deve revelar rascunhos.

## Shape

Reutilizar base PB-06, banco PB-07 e sessão PB-11; sessão, autorização, filtro e paginação são verificados em testes HTTP e SQLite.

1. `Admin products routes` (new) recebem consulta com cookie.
2. `Admin access` (new) exige sessão válida e permissão administrativa.
3. `Admin products query` (new) consulta products, filtra e ordena; `Admin products routes` (new) retorna dados.

```mermaid
flowchart LR
 A["1. Admin products routes (new)"] --> B["2. Admin access (new)"] --> C["3. Admin products query (new)"] --> D["3. Admin products routes (new)"]
```

**Changes underneath:** consulta products e admin_sessions; PB-20 utilizará as respostas.

```mermaid
erDiagram
 ADMIN_USERS ||--o{ ADMIN_SESSIONS : possui
 PRODUCTS
```

New: nothing - somente leitura das entidades dos itens anteriores.

## Surface

| Route | In | Out | Status | Who |
| --- | --- | --- | --- | --- |
| `GET /api/v1/admin/products` | cookie, `page`, `limit`, `status` opcional | `data`, `pagination` | 200, 400, 401, 403 | administrador autorizado; 401 sem sessão, 403 sem permissão |
| `GET /api/v1/admin/products/:id` | cookie, id | `data` ou erro | 200, 401, 403, 404 | administrador autorizado; 401 sem sessão, 403 sem permissão |

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Consulta administrativa | envelope `data` e paginação do PRD; 401/403 verificados na API | Proteção somente na interface não impede acesso direto. |

## Criteria

### S1: Consultar todos os estados com autorização (P1)

**Acceptance Criteria**

1. WHEN administrador autorizado solicitar listagem THEN a API SHALL retornar rascunhos e publicados, paginação padrão page 1 e limit 20, máximo 100 e total correspondente ao filtro.
2. WHEN `status` for `draft` ou `published` THEN a API SHALL retornar apenas o estado solicitado; IF for outro valor THEN SHALL responder 400.
3. The listagem SHALL ordenar por `created_at` e `id` decrescentes antes da paginação e validar inteiros positivos; página vazia retorna 200 com `data: []`.
4. WHEN administrador consultar id existente em qualquer estado THEN a API SHALL responder 200 com produto em `data`; IF inexistente ou id malformado THEN SHALL responder 404.
5. IF sessão estiver ausente, inválida ou expirada THEN a API SHALL responder 401; IF autenticado não tiver permissão administrativa THEN SHALL responder 403.
6. The testes SHALL cobrir ambos os estados, filtros, empate de data, limites, vazio e acessos 401/403 sem revelar dados.

## Out of scope

| Excluded | Why |
| --- | --- |
| Criação, edição e exclusão | PB-15–17. |
| Interface do painel | PB-20. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Detalhe e id inválido | `data` no detalhe e 404 para id malformado | user delegated; consistente com proposta de PB-09. | y |
| Permissão | provisionado como administrador tem acesso; extensões futuras passam por verificação explícita | user delegated; preserva 403 quando aplicável sem criar perfis extras. | y |

**Open questions:** blocks - PB-06, PB-07 e PB-11 precisam existir; decisões propostas nos planos anteriores não foram aprovadas.

## Differences from the source

None - não há captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-14; `PRD.md` §§10–12 e 15.
- .specs/features/pb-14/request.md — pedido do usuário.
