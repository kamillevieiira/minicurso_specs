# PB-17 — Excluir produto pela API

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

A equipe precisa remover produtos permanentemente com controle de acesso. A API de gestão e seus pré-requisitos estão planejados, não implementados nesta raiz.

## Shape

Reutilizar servidor PB-06, produtos PB-07/PB-15, autorização PB-14 e proteção CSRF PB-13. Testes HTTP e de banco isolado exercitam autorização, exclusão e ausência posterior.

1. `Delete route` (new) recebe ID, cookie, origem e token CSRF.
2. `Delete service` (new) verifica sessão, permissão e CSRF e solicita exclusão parametrizada.
3. `Product repository` (new) remove o registro em transação; `Delete route` (new) retorna 204 ou erro.

```mermaid
flowchart LR
 A["1. Delete route (new)"] --> B["2. Delete service (new)"] --> C["3. Product repository (new)"] --> D["3. Delete route (new)"]
```

**Changes underneath:** remove definitivamente registros de `products`; listagens públicas e administrativas deixam de retorná-los. Não há backfill.

```mermaid
erDiagram
 PRODUCTS
```

New: nothing - remoção de registro da entidade criada por PB-07.

## Surface

| Route | In | Out | Status | Who |
| --- | --- | --- | --- | --- |
| `DELETE /api/v1/admin/products/:id` | ID, cookie, origem e CSRF | sem corpo ou erro comum | 204, 401, 403, 404 | administrador autorizado; 401 sem sessão, 403 sem permissão ou com CSRF inválido |

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Exclusão permanente | DELETE remove o registro, sem recuperação automática | Exclusão lógica mudaria o contrato de exclusão permanente do PRD. |

## Criteria

### S1: Excluir produto autorizado (P1)

**Acceptance Criteria**

1. WHEN administrador autorizado enviar DELETE válido com CSRF e origem válidos THEN a API SHALL remover o produto e responder 204 sem corpo.
2. IF ID não existir ou for malformado THEN a API SHALL responder 404 no envelope comum.
3. IF sessão estiver inválida THEN a API SHALL responder 401; IF permissão, origem ou CSRF forem inválidos THEN SHALL responder 403 sem apagar o registro.
4. WHEN produto for excluído THEN consultas públicas e administrativas posteriores SHALL não retorná-lo.
5. The testes SHALL cobrir existência, inexistência, autorização, CSRF e permanência após reinício.

## Out of scope

| Excluded | Why |
| --- | --- |
| Confirmação visual | PB-23. |
| Recuperação automática de exclusão | Não prevista no PRD; recuperação operacional segue PB-25. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| ID inválido | Responder 404 | user delegated; consistente com propostas anteriores. | y |

**Open questions:** blocks - PB-07, PB-11, PB-13–15 precisam estar disponíveis e seus contratos anteriores reconciliados.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-17; `PRD.md` §§11–13 e 15.
- Pedido: .specs/features/pb-17/request.md
