# PB-03 — Apresentar catálogo ilustrativo

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

O PRD prevê que visitantes conheçam produtos com nome, descrição, preço e representação visual. Os arquivos da landing page mencionados no PRD não foram encontrados na raiz acessível; por isso não foi possível verificar o catálogo existente. O catálogo inicial usa exemplos, não dados reais confirmados.

Com a entrega, visitantes poderão consultar produtos ilustrativos sem depender de API ou banco e reconhecer que os dados são exemplos.

## Shape

Reutilizar a landing page e a organização de dados existentes quando sua localização for informada; se não existirem, a opção de criar arquivos precisa ser escolhida pelo usuário. Regras de apresentação devem ser verificáveis na camada acessível aos testes disponíveis no projeto, cujo ambiente ainda não foi localizado.

1. Fonte local de produtos (localização pendente) fornece dados ilustrativos.
2. Página da landing page (localização pendente) apresenta uma seção de catálogo e os cartões.
3. Visitante consulta nome, descrição, preço, representação visual e identificação de exemplos.

```mermaid
flowchart LR
    A["1. Dados ilustrativos (localização pendente)"] --> B["2. Página do catálogo (localização pendente)"]
    B --> C["3. Visitante consulta produtos ilustrativos"]
```

**Changes underneath**

| Front | What changes |
| --- | --- |
| domain | Os produtos desta fase são exemplos, não ofertas confirmadas. |
| stored data | Nenhuma migração ou persistência de aplicação. |
| readers | Visitante da landing page visualiza o catálogo; PB-18 fará integração futura. |

Data: none - dados de exemplo locais, sem banco de dados ou persistência de usuário.

## Surface

None - nothing consumed outside: nenhuma rota ou contrato de API é adicionado.

## Landing

None - nenhuma dependência, esquema persistente ou contrato externo é proposto.

## Criteria

### S1: Consultar catálogo ilustrativo (P1)

O visitante visualiza produtos de exemplo com identificação clara e informações legíveis.

**Acceptance Criteria**

1. WHEN o visitante abrir a página THEN the catálogo SHALL apresentar produtos fictícios de decoração identificados como exemplos.
2. The cartão de cada produto SHALL apresentar nome, descrição, preço em reais e imagem ou alternativa visual acessível.
3. The catálogo SHALL identificar produtos e preços como ilustrativos em texto visível.
4. IF um produto não tiver imagem disponível THEN the cartão SHALL apresentar alternativa visual acessível sem impedir a leitura dos demais dados.
5. WHEN a página for aberta sem servidor ou banco THEN the catálogo SHALL apresentar os dados locais ilustrativos.
6. The catálogo SHALL manter dados separados da apresentação e das regras de negócio.
7. WHEN o catálogo for exibido em celular, tablet ou computador THEN the conteúdo SHALL permanecer legível sem rolagem horizontal indevida.
8. The catálogo SHALL usar marcação semântica e alternativas textuais pertinentes às imagens.

## Out of scope

| Excluded | Why |
| --- | --- |
| Produtos reais e preços definitivos | Dependem de confirmação da loja. |
| Consulta à API, carregamento e tentativas | Pertencem ao PB-18. |
| Carrinho, checkout, compra e contato real | Fora do escopo inicial do PRD. |
| Cabeçalho e chamada comercial | Tratados no PB-02. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Quantidade de produtos | Recomenda-se três exemplos | Permite demonstrar a apresentação com dados variados. | n |
| Conteúdo | Exemplos fictícios de decoração | Segue a direção ilustrativa registrada no PRD. | n |
| Arquivos da página | Reutilizar existentes se localizados | O PRD menciona arquivos que não aparecem na raiz acessível. | n |

**Open questions:** blocks - Onde estão os arquivos da interface existente ou devemos planejar uma nova página? blocks - Os três exemplos fictícios e o tratamento visual propostos estão adequados? blocks - Quais larguras usar na validação visual? Recomendação: 375, 768 e 1440 pixels. A confirmação do catálogo real pela loja permanece pendente.

## Differences from the source

None - não foi fornecida captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` — PB-03 e PB-18.
- `PRD.md` §§4, 7, 12, 15 e 16 — catálogo, qualidade e decisões pendentes.
- `.specs/features/pb-03/request.md` — pedido do usuário.