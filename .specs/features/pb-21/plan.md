# PB-21 — Cadastrar produto no painel

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Administradores precisam criar produtos válidos e decidir entre rascunho e publicação com retorno claro do resultado.

## Shape

Reutilizar sessão PB-19, lista PB-20, endpoint PB-15 e proteção CSRF PB-13. Conversão de preço e tratamento de erro devem ser verificáveis em testes de cliente e integração.

1. `Create product form` (new) coleta campos do administrador.
2. `Product form adapter` (new) valida entrada e converte reais para centavos inteiros sem erro de ponto flutuante.
3. `Create product form` (new) envia ao `Admin products API` (dependência PB-15) com sessão e CSRF e mostra resultado.

```mermaid
flowchart LR
 A["1. Create product form (new)"] --> B["2. Product form adapter (new)"] --> C["3. Admin products API (PB-15)"] --> D["3. Create product form (new)"]
```

**Changes underneath:** PB-15 insere em products; lista PB-20 e catálogo público passam a ler produtos conforme status.

```mermaid
erDiagram
 PRODUCTS
```

New: nothing - apenas cria registros pela API existente.

## Surface

None - nothing consumed outside: consome POST e bootstrap CSRF dos itens anteriores.

## Landing

None - usa o contrato de produto existente.

## Criteria

### S1: Salvar produto válido (P1)

**Acceptance Criteria**

1. WHEN administrador abrir cadastro THEN o painel SHALL mostrar campos acessíveis para nome, descrição, preço, URL opcional e estado, com rascunho como padrão.
2. WHEN administrador escolher salvar rascunho ou publicar e enviar dados válidos THEN o painel SHALL converter preço em centavos, enviar CSRF e sessão e indicar carregamento.
3. The conversão SHALL preservar centavos: `89,90` → 8990 e `0,01` → 1; IF preço for negativo, inválido ou tiver mais de duas casas decimais THEN o painel SHALL impedir envio e mostrar erro de campo.
4. WHEN API responder 201 THEN o painel SHALL mostrar confirmação e atualizar ou permitir retornar à lista.
5. IF API retornar validação 400 THEN o painel SHALL mostrar erros correspondentes por campo e preservar o preenchimento; falha de rede SHALL ser informada sem afirmar sucesso.
6. IF API retornar 401 THEN o painel SHALL encaminhar ao login; IF 403 THEN SHALL informar falta de permissão ou falha de autorização.
7. The controles SHALL funcionar por teclado e permanecer legíveis em 375, 768 e 1440 px.

## Out of scope

| Excluded | Why |
| --- | --- |
| Upload de imagem e catálogo real | Fora do escopo; URL HTTPS é opcional. |
| Edição e exclusão | PB-22 e PB-23. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Preço e estados | Entrada decimal em reais; rascunho padrão; publicação explícita | user delegated; acompanha contrato de centavos e reduz publicação acidental. | y |

**Open questions:** blocks - PB-13, PB-15, PB-19 e PB-20 precisam existir; tecnologia final do painel.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-21; `PRD.md` §§8, 10–13 e 15.
- Pedido: .specs/features/pb-21/request.md
