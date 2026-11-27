# PB-04 — Apresentar diferenciais, chamada e rodapé

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

O PRD prevê comunicar diferenciais e orientar o visitante, mas a identidade e a ação comercial definitiva ainda dependem de confirmação da loja. Os arquivos da interface mencionados no PRD não foram encontrados na raiz acessível; não foi possível verificar as seções e links existentes.

Com a entrega, visitantes poderão conhecer os diferenciais apresentados como exemplos e navegar para conteúdo disponível sem interpretar a chamada como compra ou contato reais.

## Shape

Reutilizar a landing page e seus estilos quando os arquivos forem localizados; o PB-02 fornece destinos internos e o catálogo do PB-03 só poderá ser destino quando existir. Não há lógica de negócio nova; os links e resultados devem ser verificáveis na página e nas ferramentas disponíveis após localizar o projeto.

1. Conteúdo e navegação da landing page (localização pendente) oferecem seções existentes.
2. Seção de diferenciais, chamada e rodapé (a integrar à página) apresentam conteúdo ilustrativo e links internos.
3. Visitante aciona um link e chega à seção existente indicada.

```mermaid
flowchart LR
    A["1. Página e seções: localização pendente"] --> B["2. Diferenciais, chamada e rodapé"]
    B --> C["3. Visitante navega para seção existente"]
```

**Changes underneath**

| Front | What changes |
| --- | --- |
| domain | Diferenciais e identidade sem validação são apresentados como conteúdo ilustrativo, sem promessas não confirmadas. |
| stored data | Nenhuma persistência ou migração. |
| readers | Visitantes da landing page visualizam e usam as seções; PB-05 fará a validação global da interface. |

Data: none - nenhuma entidade de aplicação ou dado de usuário é armazenado.

## Surface

None - nothing consumed outside: nenhum contrato de API é criado ou alterado.

## Landing

None - nenhuma dependência técnica, migração ou contrato persistido é proposto.

## Criteria

### S1: Conhecer diferenciais e navegar pela página (P1)

O visitante encontra conteúdo ilustrativo, uma chamada útil e um rodapé com destinos existentes.

**Acceptance Criteria**

1. WHEN o visitante abrir a página THEN the página SHALL apresentar uma seção de diferenciais identificados como ilustrativos enquanto não forem confirmados.
2. The página SHALL apresentar uma chamada provisória e um rodapé com informações ou links pertinentes.
3. WHEN o visitante ativar a chamada provisória por clique ou teclado THEN the página SHALL navegar até a seção interna existente indicada pelo texto da chamada.
4. WHEN o visitante ativar cada link interno do rodapé por clique ou teclado THEN the página SHALL navegar até a seção existente indicada por aquele link.
5. WHILE a ação comercial real não estiver integrada the chamada e o rodapé SHALL não apresentar compra, pagamento ou contato real como funcional.
6. The seções SHALL usar marcação semântica, foco visível, contraste adequado e controles acessíveis por teclado.
7. WHEN a página for aberta em celular, tablet e computador THEN the seções SHALL permanecer legíveis sem rolagem horizontal indevida; larguras de verificação aguardam definição.

## Out of scope

| Excluded | Why |
| --- | --- |
| Compra, pagamento, contato real e integrações comerciais | Fora do escopo da primeira fase. |
| Implementação de catálogo e cartões | PB-03; a chamada só aponta para catálogo quando ele existir. |
| Definição de benefícios e identidade reais em nome da loja | Requer confirmação dos responsáveis. |
| Validação global com a loja | PB-05 e decisões pendentes do PRD. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Destino provisório | Recomenda-se catálogo existente, com texto “Conheça nossos produtos” | Direção ilustrativa recomendada no PRD §16; depende da existência do catálogo. | n |
| Diferenciais | Recomenda-se conteúdo ilustrativo sobre ambientes acolhedores e objetos para o dia a dia | Evita prometer serviços não confirmados. | n |
| Rodapé | Recomenda-se usar apenas links para seções existentes | Evita links quebrados e contato fictício. | n |
| Arquivos da interface | Reutilizar arquivos existentes quando encontrados | O PRD os menciona, mas não estão na raiz acessível. | n |

**Open questions:** blocks - Onde estão os arquivos da landing page ou devemos planejar uma página nova? blocks - Quais diferenciais e destino provisório serão usados? blocks - Quais larguras de tela serão verificadas? Recomenda-se 375, 768 e 1440 pixels. blocks go-live - Qual é a ação comercial definitiva e quem a confirma?

## Differences from the source

None - nenhuma captura vinculante foi fornecida.

## Sources

- `PRODUCT_BACKLOG.md` — PB-04, dependências PB-02 e PB-01.
- `PRD.md` §§4, 7, 12, 15 e 16 — componentes, acessibilidade e conteúdo pendente.
- `.specs/features/pb-04/request.md` — pedido do usuário.