# PB-08 — Listar produtos públicos

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Visitantes precisam consultar o catálogo publicado sem receber rascunhos; a API e o banco são planejados e dependem de PB-06 e PB-07.

## Shape

Reutilizar a base HTTP de PB-06 e o banco de PB-07; filtro, paginação e ordenação devem ser exercitados em testes de integração com dados persistidos.

1. `Public products route` (new) recebe GET e parâmetros.
2. `Products query` (new) valida paginação, filtra `published` e ordena antes de contar e paginar.
3. `Public products route` (new) retorna dados e metadados ou erro comum.

```mermaid
flowchart LR
 A["1. Public products route (new)"] --> B["2. Products query (new)"] --> C["3. Public products route (new)"]
```

**Changes underneath:** leitura de `products` criado em PB-07; visitantes e futura landing page PB-18 consomem a rota.

```mermaid
erDiagram
 PRODUCTS
```

New: nothing - leitura da entidade criada em PB-07.

## Surface

| Route | In | Out | Status | Who |
| --- | --- | --- | --- | --- |
| `GET /api/v1/products` | `page`, `limit` | `data`, `pagination.page`, `pagination.limit`, `pagination.total` | 200, 400 | anyone |

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Contrato da listagem | `GET /api/v1/products`; envelope e paginação do PRD §11 | Formato diferente quebraria os clientes planejados. |

## Criteria

### S1: Consultar produtos publicados (P1)

**Acceptance Criteria**

1. WHEN a listagem for solicitada THEN a API SHALL retornar 200 com apenas produtos `published` em `data` e `pagination` com página, limite e total.
2. WHEN `page` e `limit` forem omitidos THEN a API SHALL usar página 1 e limite 20.
3. IF `page` ou `limit` forem inválidos ou `limit` exceder 100 THEN a API SHALL responder 400 no envelope comum.
4. The consulta SHALL ordenar por `created_at` decrescente e por `id` decrescente em empate, antes de paginar.
5. The total SHALL contar apenas produtos publicados, independentemente da página solicitada.
6. IF não houver resultados na página THEN a API SHALL retornar 200 com `data` vazio e metadados coerentes.
7. The testes SHALL verificar publicados e rascunhos, empate de datas, limites e páginas vazias.

## Out of scope

| Excluded | Why |
| --- | --- |
| Consulta individual | PB-09. |
| Catálogo na interface e mutações | PB-18 e PB-14–17. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Ordenação e limites | Conforme contrato do PRD | Já especificados no PRD. | n |

**Open questions:** blocks - Definição de valores de página e limite inválidos e erro específico, além dos limites já explícitos no PRD; PB-06 e PB-07 precisam existir.

### Recomendações para as decisões abertas

- **Paginação:** aceitar apenas inteiros decimais positivos; usar página 1 e limite 20 quando omitidos, rejeitar zero, negativos, frações, texto e limite acima de 100 com 400.
- **Erro:** utilizar o envelope comum do PRD com código `VALIDATION_ERROR`, mensagem genérica e detalhes sobre o parâmetro inválido. Contar somente publicados e retornar lista vazia para página além do fim.
- **Dependências:** implementar após PB-06 e PB-07 e verificar ordenação e exclusão de rascunhos com dados de teste.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-08; `PRD.md` §§10, 11 e 15.
- .specs/features/pb-08/request.md — pedido do usuário.
