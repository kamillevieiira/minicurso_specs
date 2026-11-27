# PB-07 — Persistência e migração de produtos

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

A aplicação planejada precisa manter produtos íntegros após reinício; nenhum servidor ou banco foi encontrado nesta raiz.

## Shape

Reutilizar a base configurável de PB-06 e o modelo SQLite do PRD. Restrições, transações e consultas parametrizadas devem ser verificáveis com banco temporário em testes.

1. Configuração entra em `SQLite connection` (new) e determina o caminho do banco.
2. `Versioned migrations` (new) cria e evolui o esquema antes do servidor.
3. `SQLite connection` (new) fornece acesso parametrizado aos produtos, preservados após reinício.

```mermaid
flowchart LR
 A["1. SQLite connection (new)"] --> B["2. Versioned migrations (new)"] --> C["3. SQLite connection (new): produtos"]
```

**Changes underneath:** cria tabela de produtos em banco novo; não há migração de dados existentes conhecida. Consumidores posteriores: PB-08–09 e gestão administrativa.

```mermaid
erDiagram
 PRODUCTS
```

New: `products`; constraints conforme PRD §10, incluindo chave primária, status e valores em centavos.

## Surface

None - contrato HTTP de produtos pertence a PB-08 e PB-09.

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Produto persistido | `products`: id, name, description, price_cents, image_url, status, created_at, updated_at; regras do PRD §10 | Dados sem restrições no banco fragilizariam integridade. |
| Migrações | Versionadas, executadas antes do servidor | Alterações manuais não reproduzem instalação limpa. |

## Criteria

### S1: Criar e preservar armazenamento íntegro (P1)

**Acceptance Criteria**

1. WHEN as migrações forem executadas em instalação limpa THEN o SQLite SHALL criar `products` e índices para status e ordenação.
2. The banco SHALL aplicar nome de 1–120 caracteres e descrição de 1–2000 após remoção de espaços externos, preço inteiro não negativo, estado `draft` ou `published` com padrão `draft`, e imagem opcional HTTPS absoluta conforme PRD §10.
3. The conexão SHALL habilitar chaves estrangeiras e espera de bloqueio configurada, usando consultas parametrizadas e transações quando necessárias.
4. WHEN um produto válido for gravado e a aplicação reiniciada THEN o banco SHALL preservar seus dados e datas UTC ISO 8601 definidas pelo servidor.
5. The caminho do banco SHALL ser configurável por ambiente, e o arquivo SQLite SHALL ficar fora do versionamento.
6. IF um registro violar as restrições do banco THEN a gravação SHALL ser rejeitada; testes SHALL cobrir limites e valores inválidos.

## Out of scope

| Excluded | Why |
| --- | --- |
| Rotas públicas e administrativas | PB-08–09 e PB-14–17. |
| Backup, restauração e produção | PB-24–25. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Implantação | Recomenda-se uma instância com volume persistente | Corresponde à hipótese inicial do PRD. | n |

**Open questions:** blocks - Biblioteca SQLite, ferramenta de migração, valor da espera de bloqueio, implementação concreta de validação de URL e versões. blocks go-live - Hospedagem e volume persistente.

### Recomendações para as decisões abertas

- **SQLite e migrações:** escolher uma biblioteca SQLite compatível com a versão LTS adotada e uma ferramenta de migrações versionadas compatível com ela; registrar a escolha após verificar suporte ao ambiente de implantação. Recomenda-se `better-sqlite3` e migrações SQL versionadas como ponto de partida, sujeitos à compatibilidade.
- **Bloqueio:** iniciar com `busy_timeout` de 5.000 ms, configurável por ambiente, e avaliar conforme a carga observada.
- **Validação:** validar URL absoluta HTTPS na API com uma rotina de análise de URL; manter no banco restrições compatíveis com SQLite e testar os casos inválidos. A representação exata das restrições deve ser definida antes da implementação.
- **Produção:** começar com uma instância e arquivo em volume persistente, conforme o PRD; escolher hospedagem e caminho reais antes da implantação.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-07; `PRD.md` §§9–10, 12 e 15.
- .specs/features/pb-07/request.md — pedido do usuário.
