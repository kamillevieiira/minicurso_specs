# PB-16 — Editar e alterar publicação de produto

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Administradores precisam corrigir produtos e controlar se aparecem ao público; transições de status devem refletir imediatamente nas consultas públicas.

## Shape

Reutilizar criação e validação de PB-15, autorização PB-14, CSRF PB-13 e consultas públicas PB-08–09. Regras de atualização e visibilidade serão testadas por HTTP contra banco isolado.

1. `Update product route` (new) recebe identificador, campos, sessão e CSRF.
2. `Product validation` (new) valida somente campos enviados, preserva os omitidos e bloqueia acesso indevido.
3. `Product repository` (new) atualiza atomicamente os dados e `updated_at`; `Update product route` (new) responde.

```mermaid
flowchart LR
 A["1. Update product route (new)"] --> B["2. Product validation (new)"] --> C["3. Product repository (new)"] --> D["3. Update product route (new)"]
```

**Changes underneath:** altera registros de products; consultas administrativas PB-14 e públicas PB-08–09 refletem o estado salvo.

```mermaid
erDiagram
 PRODUCTS
```

New: nothing - atualiza produtos de PB-07.

```mermaid
stateDiagram-v2
 draft --> published : publicar
 published --> draft : despublicar
```

## Surface

| Route | In | Out | Status | Who |
| --- | --- | --- | --- | --- |
| `PATCH /api/v1/admin/products/:id` | id, campos parciais, cookie, origem, CSRF | produto em `data` ou erro comum | 200, 400, 401, 403, 404 | administrador autorizado; 401 sem sessão, 403 sem permissão ou CSRF inválido |

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Atualização parcial | PATCH altera somente campos enviados, atualiza `updated_at` e preserva `created_at` | Substituir campos omitidos apagaria dados. |

## Criteria

### S1: Atualizar dados e visibilidade (P1)

**Acceptance Criteria**

1. WHEN administrador autorizado enviar PATCH válido para produto existente THEN a API SHALL atualizar apenas campos enviados, preservar os omitidos e responder 200 com produto em `data`.
2. IF campo enviado violar as regras de PB-15, for desconhecido ou corpo estiver vazio THEN a API SHALL responder 400 sem alterar produto.
3. WHEN `image_url` for null THEN a API SHALL remover a imagem; campos obrigatórios não aceitam null.
4. WHEN status mudar de `draft` para `published` THEN consultas públicas PB-08 e PB-09 SHALL incluir o produto; WHEN voltar a `draft` THEN SHALL ocultá-lo.
5. WHEN atualização for bem-sucedida THEN a API SHALL atualizar `updated_at` em UTC ISO 8601 e preservar `created_at`.
6. IF produto não existir ou id for malformado THEN a API SHALL responder 404; sessão inválida gera 401 e ausência de permissão ou CSRF/origem inválida gera 403, sem alterar dados.
7. The testes SHALL cobrir atualização parcial, campo omitido, null, valores inválidos, transições em ambos os sentidos e falhas de acesso e CSRF.

## Out of scope

| Excluded | Why |
| --- | --- |
| Exclusão e interface administrativa | PB-17 e PB-22. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| PATCH vazio, campos extras e remoção de imagem | 400, 400 e null remove imagem | user delegated; evita operações ambíguas e permite remover URL opcional. | y |

**Open questions:** blocks - PB-08, PB-09, PB-13, PB-14 e PB-15 precisam estar disponíveis e seus contratos reconciliados.

## Differences from the source

None - não há captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-16; `PRD.md` §§10–13 e 15.
- .specs/features/pb-16/request.md — pedido do usuário.
