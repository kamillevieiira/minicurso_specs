# PB-22 — Editar e publicar produto no painel

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Administradores precisam atualizar informações e alterar publicação sem perder campos existentes ou concluir uma operação silenciosamente em caso de falha.

## Shape

Reutilizar formulário e conversão de PB-21, sessão PB-19, consulta PB-14 e PATCH PB-16. Alteração de campos, status e erros são verificáveis por testes do cliente e integração.

1. `Edit product form` (new) consulta dados na `Admin products API` (dependência PB-14/PB-16).
2. `Edit form adapter` (new) preenche campos, converte preço e prepara alterações parciais.
3. `Edit product form` (new) envia PATCH com CSRF e mostra resultado atualizado.

```mermaid
flowchart LR
 A["1. Edit product form (new)"] --> B["1. Admin products API (PB-14/PB-16)"] --> C["2. Edit form adapter (new)"] --> D["3. Edit product form (new)"]
```

**Changes underneath:** atualiza produtos existentes por PB-16; consultas administrativas e públicas refletem o estado salvo.

```mermaid
erDiagram
 PRODUCTS
```

New: nothing - alterações em produtos existentes por API.

```mermaid
stateDiagram-v2
 draft --> published : publicar
 published --> draft : voltar a rascunho
```

## Surface

None - nothing consumed outside: o painel usa GET e PATCH administrativos existentes.

## Landing

None - nenhum contrato externo novo; estado de publicação usa PB-16.

## Criteria

### S1: Editar produto e controlar publicação (P1)

**Acceptance Criteria**

1. WHEN administrador selecionar um produto THEN o painel SHALL mostrar carregamento e preencher nome, descrição, preço em reais, URL opcional e estado com dados da API.
2. WHEN administrador alterar campos, escolher estado e acionar “Salvar” THEN o painel SHALL enviar PATCH com sessão e CSRF e indicar carregamento.
3. WHEN API responder 200 THEN o painel SHALL mostrar confirmação e dados atualizados; ao publicar ou voltar a rascunho, o estado exibido corresponde à resposta.
4. IF preço for inválido, negativo ou tiver mais de duas casas decimais THEN o painel SHALL mostrar erro de campo sem enviar; `89,90` SHALL ser enviado como 8990 centavos.
5. IF API retornar 400 THEN o painel SHALL exibir erros por campo e preservar edição; falha de rede SHALL informar erro sem afirmar sucesso.
6. IF produto não existir THEN o painel SHALL informar indisponibilidade e oferecer retorno à lista; 401 SHALL encaminhar ao login e 403 SHALL informar ausência de permissão ou falha de autorização.
7. The controles SHALL funcionar por teclado e permanecer legíveis em 375, 768 e 1440 px.

## Out of scope

| Excluded | Why |
| --- | --- |
| Exclusão e upload de imagens | PB-23 e exclusão do escopo inicial. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Salvar e publicação | Salvar alterações e estado no mesmo PATCH; mostrar confirmação apenas após 200 | user delegated; segue PB-16 e evita falsa confirmação. | y |

**Open questions:** blocks - PB-14, PB-16, PB-19 e PB-21; tecnologia final do painel e contratos anteriores ainda não aprovados.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-22; `PRD.md` §§8, 10–13 e 15.
- Pedido: .specs/features/pb-22/request.md
