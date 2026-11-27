# PB-15 — Criar produto administrativo

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

A equipe precisa cadastrar produtos que podem iniciar como rascunho, com validação e armazenamento consistentes.

## Shape

Reutilizar autorização de PB-14, CSRF de PB-13 e SQLite/migrações de PB-07. Validação, persistência e acesso são testados por HTTP com banco isolado.

1. `Create product route` (new) recebe JSON, sessão e token CSRF.
2. `Product validation` (new) normaliza e valida dados; `Admin access` (new) e CSRF bloqueiam acesso indevido.
3. `Product repository` (new) insere produto em transação parametrizada e `Create product route` (new) responde.

```mermaid
flowchart LR
 A["1. Create product route (new)"] --> E["2. Admin access (new)"] --> B["2. Product validation (new)"] --> C["3. Product repository (new)"] --> D["3. Create product route (new)"]
```

**Changes underneath:** insere produtos no banco PB-07; listagens administrativas PB-14 e públicas PB-08 leem o resultado conforme status.

```mermaid
erDiagram
 PRODUCTS
```

New: nothing - adiciona registros em `products` existente após PB-07.

## Surface

| Route | In | Out | Status | Who |
| --- | --- | --- | --- | --- |
| `POST /api/v1/admin/products` | cookie, origem, CSRF, dados do produto | produto em `data` ou erro comum | 201, 400, 401, 403 | administrador autorizado; 401 sem sessão, 403 sem permissão ou CSRF inválido |

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Criação | `name`, `description`, `price_cents`, `image_url`, `status`; 201 `data`, draft padrão | Dados sem validação causariam inconsistência e possível exposição de rascunhos. |

## Criteria

### S1: Criar produto validado (P1)

**Acceptance Criteria**

1. WHEN administrador autorizado enviar produto válido com origem e CSRF válidos THEN a API SHALL gravá-lo e responder 201 com produto em `data`.
2. The API SHALL remover espaços externos de `name` e `description` e exigir 1–120 e 1–2000 caracteres respectivamente.
3. The API SHALL aceitar apenas `price_cents` inteiro maior ou igual a zero; `image_url` omitida ou null é opcional e, quando fornecida, deve ser URL HTTPS absoluta.
4. WHEN `status` for omitido THEN a API SHALL usar `draft`; IF informado SHALL aceitar apenas `draft` ou `published`.
5. IF entrada for inválida THEN a API SHALL retornar 400 com `VALIDATION_ERROR` sem inserir registro; campos desconhecidos são recusados.
6. IF sessão for inválida THEN a API SHALL responder 401; IF não houver permissão ou CSRF/origem for inválido THEN SHALL responder 403 sem criar produto.
7. The servidor SHALL definir `created_at` e `updated_at` UTC ISO 8601; o banco SHALL aplicar as restrições correspondentes.
8. The testes SHALL cobrir fronteiras, URL inválida, preço negativo e fracionário, padrão draft, publicação, autenticação e CSRF.

## Out of scope

| Excluded | Why |
| --- | --- |
| Upload de imagens, edição, exclusão e painel | Fora do escopo ou outros itens. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Campos extras | Recusar campos desconhecidos com 400 | user delegated; evita aceitar entrada sem efeito silenciosamente. | y |

**Open questions:** blocks - PB-07, PB-11, PB-13 e autorização de PB-14 devem estar disponíveis.

## Differences from the source

None - não há captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-15; `PRD.md` §§10–13 e 15.
- .specs/features/pb-15/request.md — pedido do usuário.
