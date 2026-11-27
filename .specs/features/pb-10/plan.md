# PB-10 — Provisionar primeiro administrador

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

A administração exige um primeiro usuário protegido; o PRD proíbe cadastro público e ainda não define responsável ou entrega segura das credenciais.

## Shape

Reutilizar conexão e migrações de PB-07; a criação será um comando local com persistência em SQLite. Normalização, unicidade e hash devem ser verificados por testes de integração sem registrar credenciais.

1. `Local provisioning command` (new) recebe dados por interface segura a definir.
2. `Admin provisioning` (new) normaliza e-mail, valida entrada e gera hash adequado à senha.
3. `SQLite admin_users` (door 1) armazena o administrador; saída informa sucesso ou falha sem segredo.

```mermaid
flowchart LR
 A["1. Local provisioning command (new)"] --> B["2. Admin provisioning (new)"] --> C["3. SQLite admin_users (door 1)"]
```

**Changes underneath:** migração cria administradores; PB-11 e PB-12 serão leitores futuros. Não há dados preexistentes de administradores conhecidos.

```mermaid
erDiagram
 ADMIN_USERS
```

New: `admin_users` com e-mail normalizado e único e hash de senha; detalhes de restrições no PRD §10.

## Surface

None - nothing consumed outside: nenhuma rota HTTP é criada. Comando local de provisionamento; formato exato, argumentos, entrada segura de senha, mensagens e códigos de saída aguardam decisão. Nenhuma rota pública de cadastro será adicionada.

## Landing

| One-way door | Literal shape | Alternative rejected |
| --- | --- | --- |
| Usuário administrativo persistido | `admin_users`: id, email normalizado e único, password_hash, created_at, updated_at | Senhas em texto ou e-mails duplicados comprometem segurança e integridade. |
| Hash de senha | Algoritmo próprio para senhas, com parâmetros definidos na implementação e revisáveis | Hash rápido genérico não é adequado para senhas. |

## Criteria

### S1: Provisionar administrador inicial com segurança (P1)

**Acceptance Criteria**

1. WHEN as migrações forem executadas em banco limpo THEN o banco SHALL criar `admin_users` com os campos do PRD e e-mail único normalizado.
2. WHEN um responsável autorizado executar o comando local com entrada válida THEN o sistema SHALL criar um administrador e informar sucesso sem exibir a senha.
3. The armazenamento SHALL conter somente hash adequado para senha, nunca a senha em texto simples.
4. IF um e-mail já existir após normalização THEN o comando SHALL recusar duplicidade sem criar outro administrador.
5. The comando e registros SHALL não expor senhas, cookies ou tokens; testes SHALL verificar duplicidade, normalização, hash e falha de entrada.
6. The aplicação SHALL não disponibilizar cadastro público de administradores.
7. WHILE o uso operacional não estiver autorizado the responsável e o processo de entrega segura das credenciais SHALL permanecer pendentes até sua definição.

## Out of scope

| Excluded | Why |
| --- | --- |
| Login, cookies e sessões | PB-11 e PB-12. |
| Recuperação de senha e cadastro público | Fora do escopo do PRD. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Entrada da senha | Recomenda-se entrada interativa sem eco, sem argumentos de linha de comando | Evita exposição casual em histórico e lista de processos. | n |

**Open questions:** blocks - Interface do comando, validação de e-mail e senha, algoritmo e parâmetros de hash e códigos de saída; dependência PB-07. blocks go-live - Responsável pelo provisionamento e entrega segura.

### Recomendações para as decisões abertas

- **Comando:** provisionar o primeiro administrador por comando local, recebendo e-mail por prompt e senha por entrada interativa sem eco; não colocar senha em argumento, variável de ambiente ou histórico. Não imprimir a senha.
- **Validação:** normalizar e-mail removendo espaços externos e convertendo para minúsculas; exigir formato válido e definir política de senha antes da implementação, sem registrar credenciais. Recomenda-se pelo menos 12 caracteres, sujeito à confirmação.
- **Hash:** usar algoritmo específico para senhas, como Argon2id com parâmetros adequados ao ambiente; validar disponibilidade da biblioteca antes de escolher. Nunca armazenar senha em texto.
- **Saída:** recomendar código 0 para sucesso e não zero para entrada inválida, duplicidade ou falha, com mensagens sem segredos; definir valores distintos se o responsável pela operação precisar automatizar o comando.
- **Responsável:** designar uma pessoa responsável pelo provisionamento e pela entrega segura das credenciais antes do uso operacional; como nenhum nome foi informado, manter pendente.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-10; `PRD.md` §§10, 12 e 16.
- .specs/features/pb-10/request.md — pedido do usuário.
