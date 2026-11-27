# PB-06 — Base do servidor e respostas comuns

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

A API planejada ainda não foi localizada no projeto; não existe base verificada para receber requisições e retornar erros consistentes.

## Shape

Reutilizar Node.js e Express definidos no PRD; PB-07 fornecerá persistência depois. Validação e tratamento de erros devem ser exercitáveis por testes HTTP.

1. Requisição HTTP entra em `Express app` (new), com configuração por ambiente.
2. `Express app` (new) aplica limite de corpo, tratamento de rotas e erros.
3. `Express app` (new) devolve JSON sob `/api/v1`, sem segredos ou detalhes internos.

```mermaid
flowchart LR
 A["1. Express app (new): requisição"] --> B["2. Express app (new): limites e erros"] --> C["3. Express app (new): JSON"]
```

**Changes underneath:** nenhuma API ou dado existente foi localizado; a base nova será consumida por PB-08 a PB-17. 

Data: none - nenhuma entidade persistida neste item.

## Surface

None - nothing consumed outside: nenhuma rota é adicionada neste item. O prefixo de rotas é `/api/v1`; o formato comum de erro é `{ "error": { "code": "...", "message": "...", "details": [] } }`. Não definir rota de produto neste item. Erros de corpo inválido ou excessivo e de rotas inexistentes precisam de códigos e limites acordados antes da construção.

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Prefixo e envelope de erro para clientes futuros | `/api/v1`; `error.code`, `error.message`, `error.details` | Respostas inconsistentes por rota dificultam integração. |

## Criteria

### S1: Receber requisições e responder erros consistentes (P1)

**Acceptance Criteria**

1. WHEN iniciada com configuração válida THEN a aplicação Node.js/Express SHALL aceitar requisições no endereço configurado sob `/api/v1`.
2. IF uma requisição exceder o limite de corpo configurado THEN a API SHALL recusá-la com erro JSON consistente e código HTTP apropriado, conforme decisão pendente.
3. IF ocorrer erro interno THEN a API SHALL responder em JSON sem expor stack trace, segredos ou detalhes internos.
4. WHILE cliente e API estiverem em origens distintas the CORS SHALL permitir apenas origens explicitamente configuradas e credenciais quando necessárias.
5. The repositório SHALL excluir segredos da configuração versionada e fornecer exemplo sem valores secretos.

## Out of scope

| Excluded | Why |
| --- | --- |
| Produtos, autenticação e banco | PB-07 a PB-17. |
| Implantação em produção | PB-24; hospedagem e origem ainda não definidas. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Origem | Recomenda-se mesma origem inicialmente | O PRD a prefere; reduz configuração CORS. | n |

**Open questions:** blocks - Limite do corpo, resposta exata para requisição excessiva e rotas desconhecidas; versão do Node e teste HTTP. blocks go-live - Hospedagem e origens permitidas.

### Recomendações para as decisões abertas

- **Ambiente:** usar versão LTS do Node.js suportada no momento da implementação e Express, registrando a versão no projeto; executar testes HTTP com a ferramenta compatível com o ambiente escolhido.
- **Requisições:** limitar corpos JSON inicialmente a 100 KB; responder 413 para corpo excessivo, 400 para JSON inválido e 404 para rota inexistente, no envelope de erro do PRD.
- **Implantação:** preferir cliente e API na mesma origem; se forem diferentes, configurar uma lista explícita de origens e credenciais somente onde necessário. Definir os endereços reais quando a hospedagem for escolhida.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-06; `PRD.md` §§9, 11, 12 e 14.
- .specs/features/pb-06/request.md — pedido do usuário.
