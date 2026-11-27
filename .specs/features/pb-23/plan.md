# PB-23 — Confirmar exclusão no painel

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Excluir um produto é permanente; um administrador precisa confirmar a intenção e receber retorno claro antes de a lista mudar.

## Shape

Reutilizar lista PB-20, sessão PB-19, CSRF PB-13 e DELETE PB-17. Os estados de confirmação, falha e atualização da lista serão verificados com testes de cliente e integração.

1. `Product list` (new) oferece a ação de excluir para um produto.
2. `Delete confirmation` (new) informa o nome e caráter permanente e permite cancelar ou confirmar.
3. `Delete client` (new) envia DELETE com CSRF à API e atualiza a lista apenas após sucesso.

```mermaid
flowchart LR
 A["1. Product list (new)"] --> B["2. Delete confirmation (new)"] --> C["3. Delete client (new)"]
```

**Changes underneath:** remoção permanente de produto via PB-17 afeta catálogo público e administrativo; recuperação operacional pertence a PB-25.

```mermaid
erDiagram
 PRODUCTS
```

New: nothing - remove registros existentes via API.

## Surface

None - nothing consumed outside: usa DELETE administrativo PB-17.

## Landing

None - contrato de exclusão permanente é definido em PB-17.

## Criteria

### S1: Confirmar ou cancelar exclusão (P1)

**Acceptance Criteria**

1. WHEN administrador acionar “Excluir” em um produto THEN o painel SHALL mostrar confirmação com o nome do produto, aviso de exclusão permanente e opções “Cancelar” e “Excluir”.
2. WHEN administrador acionar “Cancelar” THEN o painel SHALL fechar a confirmação, retornar o foco ao controle de origem e não enviar DELETE.
3. WHEN administrador confirmar THEN o painel SHALL enviar DELETE com sessão, origem e CSRF e indicar carregamento até a resposta.
4. WHEN API responder 204 THEN o painel SHALL fechar a confirmação, informar sucesso e atualizar a lista; se a página atual ficar vazia e houver página anterior, SHALL solicitá-la.
5. IF API falhar THEN o painel SHALL informar erro sem afirmar exclusão; 401 SHALL encaminhar ao login e 403 SHALL informar falta de permissão ou falha de autorização.
6. The confirmação SHALL ser utilizável por teclado, com foco visível e retorno de foco após cancelamento; testes SHALL verificar cancelar, confirmar, falhas e atualização da lista.

## Out of scope

| Excluded | Why |
| --- | --- |
| Lixeira e recuperação no painel | Não fazem parte do escopo do PRD. |
| Excluir dados diretamente no banco pelo navegador | A API faz a autorização e a operação. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Confirmação | Mostrar nome do produto, aviso permanente e cancelar/excluir | user delegated; reduz erro sem adicionar fluxo de negócio. | y |

**Open questions:** blocks - PB-13, PB-17, PB-19 e PB-20 precisam existir; tecnologia final do painel.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-23; `PRD.md` §§8, 11–13 e 15.
- Pedido: .specs/features/pb-23/request.md
