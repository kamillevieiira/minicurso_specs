# PB-24 — Configurar persistência para implantação

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

A aplicação integrada precisa preservar dados entre reinícios e usar comunicação segura; hospedagem, domínio e volume persistente ainda não foram definidos.

## Shape

Reutilizar configuração PB-06, SQLite e migrações PB-07 e cookie de sessão PB-11. Conferências de configuração e testes no ambiente escolhido verificam persistência e acesso HTTPS sem executar publicação neste planejamento.

1. `Deployment configuration` (new) fornece endereço, origens e caminho do banco por ambiente.
2. `Migration runner` (new) aplica migrações no volume persistente antes de `Server startup` (new).
3. `Server startup` (new) atende por HTTPS no ambiente configurado e usa cookies seguros e CORS restrito.

```mermaid
flowchart LR
 A["1. Deployment configuration (new)"] --> B["2. Migration runner (new)"] --> C["2. Server startup (new)"] --> D["3. Server startup (new)"]
```

**Changes underneath:** banco SQLite passa a residir em volume persistente; consumidores continuam usando a API. Não há migração de dados existentes identificada; caso haja banco anterior, planejar transferência separadamente antes de alterar dados.

```mermaid
erDiagram
 PRODUCTS
 ADMIN_USERS ||--o{ ADMIN_SESSIONS : possui
```

New: nothing - usa esquema dos itens anteriores.

## Surface

None - nothing consumed outside: não adiciona rota; preserva prefixo e contratos existentes.

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Persistência operacional | SQLite em volume persistente acessível à instância; caminho por ambiente | Arquivo em armazenamento efêmero se perde ao reiniciar ou substituir instância. |
| Topologia | Uma instância de escrita inicialmente | Múltiplas instâncias de escrita exigem reavaliar SQLite e concorrência. |

## Criteria

### S1: Preparar inicialização persistente e segura (P1)

**Acceptance Criteria**

1. WHEN aplicação iniciar no ambiente escolhido THEN migrações SHALL executar antes de o servidor aceitar tráfego; IF falharem THEN o servidor SHALL não iniciar.
2. The caminho SQLite SHALL apontar para volume persistente configurável, com segredos e arquivo de banco fora do versionamento.
3. WHEN aplicação reiniciar no ambiente de teste de implantação THEN produtos gravados anteriormente SHALL permanecer disponíveis.
4. WHILE em produção the acesso SHALL usar HTTPS e cookies de sessão com `Secure`; cliente e API em origens distintas SHALL permitir apenas origens explícitas e credenciais necessárias.
5. The documentação operacional SHALL registrar que múltiplas instâncias de escrita ou concorrência elevada exigem reavaliar o uso de SQLite.
6. The verificações SHALL cobrir migração em instalação limpa, falha de migração, persistência após reinício e configuração de origem e cookie.

## Out of scope

| Excluded | Why |
| --- | --- |
| Publicar ou alterar dados de produção | Requer ação separada e ambiente definido. |
| Política e teste de backup | PB-25. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Topologia | Uma instância com volume persistente e cliente/API na mesma origem | user delegated; acompanha recomendação do PRD. | y |

**Open questions:** blocks go-live - Provedor, domínio, caminho do volume, origens e acesso ao ambiente precisam ser definidos; PB-06, PB-07 e PB-11 devem existir.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-24; `PRD.md` §§9, 12 e 14–16.
- Pedido: .specs/features/pb-24/request.md
