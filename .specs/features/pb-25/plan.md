# PB-25 — Fazer backup e testar restauração

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

O banco persistente precisa ser recuperável após falhas; frequência, retenção, responsável e ambiente de implantação ainda não foram confirmados.

## Shape

Reutilizar banco persistente PB-24 e mecanismo de backup consistente com SQLite, incluindo WAL quando aplicável. O resultado será verificado com restauração em destino isolado, sem sobrescrever dados ativos.

1. `Backup operation` (new) gera cópia consistente por mecanismo apropriado do SQLite.
2. `Backup storage` (new) guarda cópias conforme frequência, retenção, acesso e responsável definidos.
3. `Restore verification` (new) restaura em local isolado, verifica integridade e compara dados representativos; registra resultado.

```mermaid
flowchart LR
 A["1. Backup operation (new)"] --> B["2. Backup storage (new)"] --> C["3. Restore verification (new)"]
```

**Changes underneath:** cria cópias operacionais do banco; produção ativa não é alterada pela verificação. O responsável técnico consulta o procedimento e resultado.

```mermaid
erDiagram
 PRODUCTS
 ADMIN_USERS ||--o{ ADMIN_SESSIONS : possui
```

New: cópias de backup protegidas; nenhum novo esquema de aplicação.

## Surface

None - nothing consumed outside: procedimento operacional; comando, agendador e local dependem do ambiente selecionado.

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Cópias operacionais | Backup consistente do SQLite, proteção de acesso, destino separado e restauração testada em local isolado | Copiar apenas arquivo ativo sem considerar WAL pode produzir cópia inconsistente. |
| Retenção | Recomenda-se diário por 14 dias, sujeito à validação operacional antes de produção | Sem frequência e retenção definidas não há expectativa verificável de recuperação. |

## Criteria

### S1: Gerar e verificar recuperação (P1)

**Acceptance Criteria**

1. WHEN backup for executado THEN o procedimento SHALL gerar cópia consistente com o mecanismo do SQLite, incluindo transações confirmadas e tratamento adequado de WAL.
2. WHEN teste de restauração for executado THEN o procedimento SHALL restaurar em destino isolado sem sobrescrever o banco ativo.
3. WHEN restauração terminar THEN o responsável SHALL executar verificação de integridade SQLite e conferir produtos e dados representativos; o resultado e horário SHALL ser registrados.
4. IF backup ou restauração falhar THEN o procedimento SHALL registrar falha e informar o responsável sem marcar a cópia como verificada.
5. IF frequência, retenção, local protegido ou responsável não estiverem definidos THEN a preparação para produção SHALL permanecer pendente; recomendação inicial: backup diário com retenção de 14 dias e teste de restauração mensal.
6. The teste SHALL incluir banco com escrita/WAL quando aplicável, erro de backup e restauração sem afetar dados ativos.

## Out of scope

| Excluded | Why |
| --- | --- |
| Restaurar ou alterar banco de produção | Ação operacional separada, sujeita à autorização explícita. |
| Escolher provedor ou publicar aplicação | PB-24 e decisão de implantação. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Frequência e teste | Diário, 14 dias de retenção; teste mensal em local isolado | user delegated; proposta inicial a adaptar ao risco e ambiente reais. | y |
| Responsável | Designar responsável técnico antes de produção | O usuário delegou recomendações, mas uma pessoa real ainda não foi identificada. | n |

**Open questions:** blocks go-live - Identificar responsável, armazenamento protegido, agendador e permissões no ambiente de implantação; confirmar adequação da retenção e teste ao negócio. Depende de PB-24.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-25; `PRD.md` §§12 e 14–16.
- Pedido: .specs/features/pb-25/request.md
