# PB-18 — Integrar catálogo público à API

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

A landing page inicial usa exemplos, mas visitantes precisam ver produtos publicados da API e compreender carregamento, vazio e falhas.

## Shape

Reutilizar interface PB-03/PB-05 e listagem pública paginada PB-08; arquivos ainda não foram localizados nesta raiz. Transformação de preço e estados serão testados no cliente e por integração com a API.

1. `Public catalog` (new) solicita página inicial ao `Public API` (dependência PB-08).
2. `Catalog adapter` (new) converte centavos e dados para apresentação sem recorrer a exemplos quando houver erro.
3. `Public catalog` (new) apresenta produtos, carregamento, vazio ou erro e permite tentar novamente e navegar páginas.

```mermaid
flowchart LR
 A["1. Public catalog (new)"] --> B["1. Public API (PB-08)"] --> C["2. Catalog adapter (new)"] --> D["3. Public catalog (new)"]
```

**Changes underneath:** consumidores passam a ler `products` publicados pela API; após validação, dados fictícios deixam de alimentar a landing page.

```mermaid
erDiagram
 PRODUCTS
```

New: nothing - leitura de produtos da API; sem alteração do esquema.

## Surface

None - nothing consumed outside: o cliente consome `GET /api/v1/products` de PB-08 e não adiciona rota pública.

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Fonte do catálogo | API paginada do PB-08; dados fictícios removidos após validação | Fallback para exemplos durante falhas poderia apresentá-los como produtos reais. |

## Criteria

### S1: Consultar produtos publicados e lidar com estados (P1)

**Acceptance Criteria**

1. WHEN visitante abrir catálogo THEN a página SHALL indicar carregamento e consultar a primeira página da API pública.
2. WHEN a API retornar produtos THEN a página SHALL apresentar nome, descrição, imagem ou alternativa acessível e preço em reais formatado de `price_cents`; 8900 → R$ 89,00 e 0 → R$ 0,00.
3. IF a API retornar lista vazia na primeira página THEN a página SHALL informar que não há produtos disponíveis.
4. IF a consulta falhar THEN a página SHALL informar erro, não exibir dados fictícios como reais e oferecer “Tentar novamente”; WHEN visitante acionar o controle THEN SHALL repetir a consulta.
5. WHEN houver mais páginas THEN a página SHALL permitir ao visitante navegar entre páginas disponíveis e apresentar o resultado da página selecionada; nenhum produto publicado fica inacessível por truncamento silencioso.
6. WHEN integração estiver validada THEN dados fictícios SHALL deixar de alimentar a landing page; a chamada comercial definitiva permanece dependente da loja.
7. The testes SHALL cobrir sucesso, valores monetários, vazio, falha, nova tentativa e múltiplas páginas; controles SHALL funcionar por teclado.

## Out of scope

| Excluded | Why |
| --- | --- |
| Cadastro e gestão administrativa | PB-19–23. |
| Integração comercial real | Fora do escopo inicial; destino depende da loja. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Navegação de páginas | Controles anterior/próxima usando paginação da API | user delegated; evita ocultar produtos além da primeira página. | y |
| Estado de falha | Mensagem e nova tentativa sem dados ilustrativos | user delegated; protege a distinção entre exemplos e catálogo real. | y |

**Open questions:** blocks - Localizar ou implementar interface PB-03/PB-05 e API PB-08. blocks go-live - Ação comercial definitiva depende da loja.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-18; `PRD.md` §§5, 7, 11–13 e 15–16.
- Pedido: .specs/features/pb-18/request.md
