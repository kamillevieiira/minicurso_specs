# PB-09 — Consultar produto público individual

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Um visitante deve poder obter dados de um produto publicado sem descobrir rascunhos. A API e o banco ainda dependem de PB-06 e PB-07.

## Shape

Reutilizar a base HTTP de PB-06, o banco de PB-07 e os critérios de visibilidade de PB-08; validar acesso com testes HTTP e dados de ambos os estados.

1. `Public product route` (new) recebe o identificador.
2. `Product lookup` (new) consulta apenas um registro publicado por consulta parametrizada.
3. `Public product route` (new) devolve dados ou erro comum 404.

```mermaid
flowchart LR
 A["1. Public product route (new)"] --> B["2. Product lookup (new)"] --> C["3. Public product route (new)"]
```

**Changes underneath:** leitura de `products` criado em PB-07; consumidores públicos só veem publicados.

```mermaid
erDiagram
 PRODUCTS
```

New: nothing - somente leitura de produtos existentes.

## Surface

| Route | In | Out | Status | Who |
| --- | --- | --- | --- | --- |
| `GET /api/v1/products/:id` | identificador | produto público ou erro | 200, 404 | Qualquer pessoa. |

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Contrato de detalhe | `GET /api/v1/products/:id`; 404 para rascunho ou inexistente | Expor estado de rascunho revelaria informação não pública. |

## Criteria

### S1: Consultar produto publicado por identificador (P1)

**Acceptance Criteria**

1. WHEN um visitante consultar um identificador publicado THEN a API SHALL responder 200 com os dados públicos do produto.
2. IF o identificador corresponder a rascunho THEN a API SHALL responder 404 sem revelar dados do produto.
3. IF o identificador não existir THEN a API SHALL responder 404 no envelope comum.
4. The testes SHALL cobrir produto publicado, rascunho, inexistente e um identificador inválido conforme decisão pendente.

## Out of scope

| Excluded | Why |
| --- | --- |
| Listagem e administração | PB-08 e PB-14–17. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Existência da infraestrutura | PB-06 e PB-07 estarão disponíveis antes da implementação | Dependências do backlog. | n |

**Open questions:** blocks - Envelope exato da resposta 200 para detalhe e tratamento de identificador malformado; PB-06 e PB-07 precisam existir.

### Recomendações para as decisões abertas

- **Resposta:** retornar o produto publicado em `{ "data": { ... } }`, em linha com o envelope de criação do PRD.
- **Identificador inválido:** responder 404 no envelope comum tanto para identificador malformado quanto para inexistente ou rascunho, sem revelar dados internos.
- **Dependências:** usar a infraestrutura de PB-06 e PB-07 e testar publicado, rascunho, inexistente e identificador inválido.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-09; `PRD.md` §§10, 11 e 15.
- .specs/features/pb-09/request.md — pedido do usuário.
