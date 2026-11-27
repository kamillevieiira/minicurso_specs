# PB-19 — Entrar e sair do painel

**Approved**: pendente
**Settled mid-build:** none
**Review:** pendente
**Fix pass:** pendente

## Problem

Administradores precisam iniciar e encerrar sessão e receber orientação clara em falhas e expiração.

## Shape

Reutilizar autenticação PB-11, sessão PB-12 e bootstrap CSRF PB-13; painel é uma interface nova cuja tecnologia ainda não está definida. Comportamentos serão verificados com testes de cliente e navegação no navegador.

1. `Admin login view` (new) solicita token ao `Auth API` (dependência PB-11–13) e coleta credenciais.
2. `Admin session client` (new) autentica, consulta sessão e coordena token CSRF.
3. `Admin login view` (new) mostra resultado; ação de sair invalida sessão e retorna ao login.

```mermaid
flowchart LR
 A["1. Admin login view (new)"] --> B["1. Auth API (PB-11–13)"] --> C["2. Admin session client (new)"] --> D["3. Admin login view (new)"]
```

**Changes underneath:** consome sessões de PB-11–13; PB-20–23 usam o mesmo estado de autenticação.

```mermaid
erDiagram
 ADMIN_USERS ||--o{ ADMIN_SESSIONS : possui
```

New: nothing - nenhuma entidade persistida nova no cliente.

## Surface

None - nothing consumed outside: interface consome rotas de autenticação e CSRF planejadas, sem criar API.

## Landing

None - a interface não adiciona contrato externo ou armazenamento persistente de credenciais.

## Criteria

### S1: Entrar e sair com sessão protegida (P1)

**Acceptance Criteria**

1. WHEN visitante abrir login THEN a tela SHALL mostrar campos acessíveis de e-mail e senha e controle “Entrar”.
2. WHEN administrador acionar “Entrar” THEN a tela SHALL indicar carregamento, obter CSRF, enviar credenciais e, em sucesso, mostrar a área administrativa disponível.
3. IF login falhar por credenciais THEN a tela SHALL apresentar mensagem genérica; IF falhar por rede ou limite THEN SHALL explicar o estado e permitir nova tentativa sem expor segredo.
4. WHEN administrador acionar “Sair” THEN o cliente SHALL enviar logout com CSRF e, após sucesso, mostrar login.
5. IF sessão expirar ou API retornar 401 THEN a interface SHALL redirecionar ao login; IF retornar 403 THEN SHALL informar ausência de permissão ou falha de autorização sem divulgar dados internos.
6. The controles SHALL ser acessíveis por teclado com foco visível; a interface SHALL não armazenar senha ou token de sessão em armazenamento local.
7. The testes SHALL cobrir sucesso, credenciais inválidas, falha de rede, 429, 401, 403, CSRF e logout.

## Out of scope

| Excluded | Why |
| --- | --- |
| Recuperação de senha ou cadastro público | Fora do escopo do PRD. |
| Gestão de produtos | PB-20–23. |

## Assumptions

| Assumption | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Tecnologia e responsividade | HTML, CSS e JavaScript sem framework como ponto de partida; testar 375, 768 e 1440 px | user delegated; mantém solução simples e consistente com interface inicial, sujeita à verificação do projeto. | y |

**Open questions:** blocks - PB-11–13 e estrutura real da aplicação; origens reais e hospedagem para configuração final.

## Differences from the source

None - nenhuma captura vinculante.

## Sources

- `PRODUCT_BACKLOG.md` PB-19; `PRD.md` §§8, 11–12 e 15.
- Pedido: .specs/features/pb-19/request.md
