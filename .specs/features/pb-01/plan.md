# PB-01 — Validar conteúdo e direção da experiência

**Approved**: 2026-11-26 - user: "SIM"
**Settled mid-build:** user: "coloque oq vc recomenda" — registrar recomendações como propostas, mantendo confirmação da loja pendente.
**Review:** pendente
**Fix pass:** pendente

## Problem

A identidade e o conteúdo definitivo da loja ainda não estão definidos. Quem prepara e valida a landing page não consegue distinguir escolhas confirmadas de exemplos apenas pela interface. O PRD informa que nome, segmento, identidade visual, produtos reais e ação comercial dependem de definição, e que a validação visual com a loja está pendente (PRD §§1, 4 e 16).

Ao concluir o item, a equipe poderá consultar no PRD quais decisões foram confirmadas pela loja e quais permanecem pendentes, sem apresentar conteúdo fictício como definitivo.

## Shape

Reutilizar o `PRD.md` como documento único de planejamento e sua seção de decisões pendentes, sem criar uma segunda fonte de verdade. Não há regras de software a implementar: a verificação consiste em confrontar o registro com as respostas fornecidas pelos responsáveis.

1. `PRODUCT_BACKLOG.md` (exists) e `PRD.md` (exists) — fornecem os tópicos e o estado conhecido.
2. Responsável pela loja — confirma ou deixa em aberto cada tópico; somente respostas efetivamente recebidas são consideradas confirmadas.
3. `PRD.md` (exists) — registra o resultado e mantém pendências identificadas, junto com a origem da confirmação quando houver.
4. Saída: equipe consulta o PRD para orientar o conteúdo ilustrativo e a validação posterior da interface.

```mermaid
flowchart LR
    A["1. PRODUCT_BACKLOG.md (exists)"] --> B["2. Responsável pela loja"]
    P["1. PRD.md (exists)"] --> B
    B --> C["3. PRD.md (exists)"]
    C --> D["4. Equipe consulta decisões e pendências"]
```

**Changes underneath**

| Front | What changes |
| --- | --- |
| domain | Uma decisão só é considerada confirmada quando houver resposta da loja; exemplos atuais continuam ilustrativos. |
| stored data | Registro documental no PRD; não há migração de dados de aplicação. |
| readers | Equipe de produto e responsáveis por PB-02–PB-05 e PB-18 consultam o registro. |

Data: none - nenhuma entidade da aplicação ou banco é criada ou alterada.

## Surface

None - nothing consumed outside: não há rota ou contrato de software novo.

## Landing

None - o item registra decisões no documento existente e não introduz esquema, dependência ou contrato técnico.

## Criteria

### S1: Registrar decisões e pendências da loja (P1)

O responsável consegue diferenciar decisões confirmadas de informações ainda pendentes.

**Acceptance Criteria**

1. The registro no PRD SHALL identificar separadamente nome, segmento, público, identidade visual, referências visuais, produtos e ação comercial.
2. WHEN a loja confirmar um dos tópicos THEN the registro no PRD SHALL indicar o valor confirmado e a fonte ou responsável pela confirmação.
3. IF não houver confirmação da loja para um tópico THEN the registro no PRD SHALL identificá-lo como pendente, sem apresentar hipótese como decisão.
4. WHILE nome, identidade, produtos, imagens ou preços forem exemplos não confirmados the registro no PRD SHALL identificá-los como ilustrativos.
5. WHEN a equipe consultar o registro THEN the registro no PRD SHALL indicar que a ação comercial definitiva depende de definição antes da integração, conforme o PRD.

## Out of scope

| Excluded | Why |
| --- | --- |
| Implementar ou alterar a landing page | PB-02 a PB-05 tratam da interface. |
| Definir identidade, conteúdo ou ação em nome da loja | Decisões pertencem aos responsáveis pela loja. |
| API, painel, banco, implantação e integrações comerciais reais | Não fazem parte do PB-01. |
| Declarar validação visual concluída sem avaliação da loja | O PRD registra essa validação como pendente. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Local do registro de decisões | Atualizar o PRD existente | PRD §1 o define como documento único de planejamento. | n |
| Ausência de resposta da loja | Registrar como pendente | O próprio PB-01 admite decisões pendentes. | n |

**Open questions:** open - Quem representa a loja e poderá confirmar os tópicos? blocks go-live - Qual será a ação comercial definitiva antes da integração? As respostas de produto não são presumidas.

## Differences from the source

None - nenhuma captura ou interface vinculante foi fornecida para este item.

## Sources

- `PRODUCT_BACKLOG.md` — PB-01, objetivo e aceite.
- `PRD.md` §§1, 4, 7, 14 e 16 — exemplos, validação visual e decisões pendentes.
- `.specs/features/pb-01/request.md` — pedido do usuário.