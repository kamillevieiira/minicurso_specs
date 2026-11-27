# PB-20 — Listar produtos no painel

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

O administrador precisa localizar produtos, inclusive rascunhos, e entender o estado da consulta.

## Shape

Reutilizar sessão PB-19 e listagem administrativa PB-14. Paginação, filtros e estados devem ser testados no cliente e em integração com a API.

1. `Admin product list` (new) solicita produtos à `Admin products API` (dependência PB-14).
2. `List state` (new) aplica filtro e paginação enviando parâmetros à API.
3. `Admin product list` (new) apresenta resultados ou estado apropriado.

```mermaid
flowchart LR
 A["1. Admin product list (new)"] --> B["1. Admin products API (PB-14)"] --> C["2. List state (new)"] --> D["3. Admin product list (new)"]
```

**Changes underneath:** somente leitura de produtos e sessão; tela é consumidora das APIs PB-14 e PB-19.

```mermaid
erDiagram
 PRODUCTS
 ADMIN_SESSIONS
```

New: nothing - nenhum dado persistido novo.

## Surface

None - nothing consumed outside: consome GET administrativo PB-14 sem adicionar rota.

## Landing

None - filtros e paginação usam contrato existente.

## Criteria

### S1: Consultar e filtrar produtos (P1)

**Acceptance Criteria**

1. WHEN administrador abrir lista autenticado THEN o painel SHALL mostrar carregamento e consultar primeira página.
2. WHEN houver resultados THEN a lista SHALL mostrar nome, preço em reais e status de cada produto, inclusive rascunhos.
3. WHEN administrador selecionar filtro todos, rascunhos ou publicados THEN a lista SHALL solicitar a primeira página correspondente e mostrar apenas a resposta recebida.
4. WHEN houver páginas disponíveis THEN os controles anterior/próxima SHALL solicitar e mostrar a página escolhida; controles indisponíveis permanecem desabilitados.
5. IF a lista estiver vazia THEN o painel SHALL informar ausência de produtos para o filtro atual; IF houver falha de rede THEN SHALL informar erro e permitir nova tentativa.
6. IF API retornar 401 THEN o painel SHALL encaminhar ao login; IF retornar 403 THEN SHALL informar ausência de permissão.
7. The controles SHALL ser utilizáveis por teclado e permanecer legíveis em 375, 768 e 1440 px, sem rolagem horizontal indevida.

## Out of scope

| Excluded | Why |
| --- | --- |
| Criar, editar e excluir | PB-21–23. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Filtros, navegação e telas | Todos/rascunhos/publicados; anterior/próxima; 375, 768 e 1440 px | user delegated; acompanha a API e mantém navegação simples. | y |

**Open questions:** blocks - Implementação PB-14 e PB-19; tecnologia final do painel.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-20; `PRD.md` §§8, 11–12 e 15.
- Pedido: .specs/features/pb-20/request.md
