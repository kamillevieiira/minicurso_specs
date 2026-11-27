# PB-05 — Responsividade e acessibilidade

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Visitantes precisam conseguir ler e navegar na landing page em dispositivos e por teclado. O PRD informa que existe uma interface inicial, mas ela não foi encontrada na pasta acessível e não foi validada com a loja.

## Shape

Reutilizar a interface de PB-02 a PB-04 quando localizada ou implementada. Não há regras de servidor; validação se dá no navegador e em verificações de acessibilidade disponíveis no projeto.

1. `Landing page` (dependência PB-02–04) apresenta seções e cartões ao visitante.
2. `Landing page` responde a mudanças de largura e à navegação por teclado.
3. Responsável pela loja avalia visualmente a página e o resultado é registrado no PRD.

```mermaid
flowchart LR
 A["1. Landing page: PB-02–04"] --> B["2. Landing page: navegador e teclado"] --> C["3. Validação visual com loja"]
```

**Changes underneath:** ajustes na interface existente; não há migração de dados.

Data: none - não há dados persistidos novos.

## Surface

None - nenhuma rota ou contrato é criado.

## Landing

None - alterações de apresentação são reversíveis.

## Criteria

### S1: Consultar e navegar com acessibilidade (P1)

**Acceptance Criteria**

1. WHEN a página for aberta nas larguras de celular, tablet e computador acordadas THEN a página SHALL apresentar as seções e cartões legíveis sem rolagem horizontal indevida.
2. WHEN o visitante percorrer controles com Tab e Shift+Tab THEN cada controle SHALL receber foco visível e ser acionável pelo teclado.
3. The interface SHALL utilizar marcação semântica e alternativas textuais adequadas às imagens informativas.
4. The texto e controles SHALL ter contraste suficiente, aferido por ferramenta compatível com o critério escolhido.
5. WHEN a loja validar a interface THEN o resultado SHALL ser registrado no PRD sem declarar aprovação antes de recebê-la.

## Out of scope

| Excluded | Why |
| --- | --- |
| API, painel, banco e conteúdo real | Fases posteriores ou decisões da loja. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Viewports | Recomenda-se 375, 768 e 1440 px | Cobrem tamanhos representativos; não substituem responsividade entre eles. | n |

**Open questions:** blocks - Localização da página e conclusão de PB-02–04; larguras de validação. blocks go-live - Disponibilidade da loja para validação visual.

### Recomendações para as decisões abertas

- **Interface:** localizar e reutilizar os arquivos da landing page. Se não existirem, criar a interface pelos itens PB-02 a PB-04 antes de validar este item; não declarar a validação concluída sem a página.
- **Tamanhos:** verificar 375 × 812, 768 × 1024 e 1440 × 900 pixels e conferir também tamanhos intermediários; usar contraste WCAG AA como referência de verificação.
- **Validação com a loja:** solicitar a avaliação de uma pessoa responsável e registrar o resultado no PRD; manter pendente se a pessoa ainda não estiver disponível.

## Differences from the source

None - nenhuma captura visual vinculante foi fornecida.

## Sources

- `PRODUCT_BACKLOG.md` PB-05; `PRD.md` §§4, 12 e 15.
- .specs/features/pb-05/request.md — pedido do usuário.
