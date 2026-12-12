# Issue aberta pela IA entra no board "Controle Online" (Backlog)

Issue: ControleOnline/api-platform-mcp#170 · Casos: ControleOnline/app-community#1873 e #1874 (achadas fora do board em 08/12/2026).

**Regra:** toda issue criada pela IA com a tool `github_create_issue` é adicionada ao GitHub Project 1 **"Controle Online"** com `Status = Backlog`. Sem isso a task fica invisível para a esteira.

**Como funciona** (`McpGithubTools::create` → `McpGithubBoard::addToBacklog`):
1. `POST /repos/ControleOnline/{repo}/issues` cria a issue (REST não coloca a issue em nenhum board).
2. GraphQL lê o projeto `organization(ControleOnline).projectV2(number: 1)` e a opção `Backlog` do campo `Status`.
3. `addProjectV2ItemById` com o `node_id` da issue.
4. `updateProjectV2ItemFieldValue` com a opção `Backlog`.

**Falha no board:** a issue **não** é perdida. A tool responde `OK: issue #N created: <link>. WARNING: the issue was NOT added to the board "Controle Online" (<motivo>) ...` e a IA avisa o usuário para adicionar a issue ao board manualmente. Causas comuns: token `GITHUB_ISSUES_TOKEN` sem escopo `project` (Projects v2), opção `Backlog` renomeada ou projeto inexistente.

**Sucesso:** `OK: issue #N created: <link>. Added to the board "Controle Online" in Backlog.`

Fora do escopo: o gerenciador de tickets externo (`ticket_manager_create_task` / `McpTicketManager`, inclusive GitHub de outro dono) não usa o board da Controle Online.

Teste: `tests/Service/McpGithubToolsTest.php` (`testCreatedIssueIsAddedToTheBoardInBacklog`, `testBoardFailureIsReportedAndTheIssueIsKept`, `testMissingBacklogOptionIsReportedWithoutAddingTheItem`).
