# Acordos da Equipe

## Controle de Versão (Git)

Este documento define os padrões que a equipe deve seguir para garantir um histórico de código limpo, rastreável e de fácil entendimento por todos.

---

## Branches Principais

O projeto possui duas branches protegidas e permanentes:

| Branch | Finalidade |
|---|---|
| `main` | Branch de desenvolvimento. Toda a evolução do código acontece aqui. |
| `production` | Branch de produção. Reflete exatamente o que está no ar para os usuários. |

**Regras obrigatórias:**

- Nenhum commit deve ser feito diretamente em `main` ou `production`.
- Nenhum merge pode ser feito diretamente para `production` — todo merge para produção parte obrigatoriamente da `main`.
- O merge para qualquer branch principal só é aprovado após passar pelo workflow de testes automatizados.
- Ao fim de uma grande entrega, realiza-se o merge de `main` → `production`.

---

## Fluxo de Trabalho

```
production
    ↑
   (merge apenas ao fim de grandes entregas, após aprovação dos testes)
    |
  main  ←──────────────────────────────────────────────────────┐
    |                                                          |
    └──→ feature/nome-da-funcionalidade                        |
    └──→ fix/nome-do-bug                                       |
    └──→ refactor/nome-da-refatoracao  ─── merge após testes ──┘
    └──→ ...
```

1. A partir da `main`, crie uma nova branch com o prefixo adequado.
2. Faça seus commits nessa branch seguindo o padrão definido abaixo.
3. Abra um Pull Request para a `main`.
4. O merge só será aprovado após o workflow de testes passar.
5. Ao final de um ciclo de entregas, a `main` é mergeada na `production`.

---

## Nomenclatura de Branches

As branches devem ser criadas **em inglês**, com letras minúsculas e palavras separadas por hífen (`-`).

**Formato:** `<prefixo>/<descricao-curta>`

**Exemplos:**
- `feature/user-login`
- `fix/payment-null-pointer`
- `refactor/order-service`

### Prefixos de Branch

| Prefixo | Quando usar |
|---|---|
| `feature/` | Criação de uma nova funcionalidade no sistema. |
| `fix/` | Correção de um bug ou comportamento inesperado. |
| `refactor/` | Refatoração de código existente sem alterar comportamento. |
| `hotfix/` | Correção urgente de um problema crítico em produção. |
| `chore/` | Tarefas de manutenção, atualização de dependências, configurações de ambiente, CI/CD, etc. |
| `docs/` | Criação ou atualização de documentação. |
| `test/` | Criação ou ajuste de testes sem alterar código de produção. |
| `release/` | Preparação de uma nova versão para entrega (versionamento, changelogs, etc.). |

---

## Padrão de Commits (Conventional Commits em Português)

Os commits seguem a especificação **Conventional Commits**, porém com a **mensagem escrita em português**.

**Formato:**

```
<prefixo>: <descrição no gerúndio, em português>
```

**Exemplos:**
- `feat: criando login para o usuário`
- `fix: corrigindo erro de validação no formulário de cadastro`
- `refactor: extraindo lógica de autenticação para um serviço separado`

### Regras Gerais para Commits

- Prefira **commits pequenos e focados** — cada commit deve representar uma única alteração lógica.
- **Evite commits que agrupem alterações em classes ou módulos muito diferentes entre si.** Se você mexeu no serviço de usuário e na configuração do banco de dados, separe em dois commits.
- A descrição deve ser escrita no **gerúndio** e de forma clara, como se estivesse explicando o que aquela mudança faz.
- Não termine a mensagem com ponto final.

### Prefixos de Commit

| Prefixo | Quando usar | Exemplo |
|---|---|---|
| `feat` | Adição de uma nova funcionalidade ao sistema. | `feat: criando tela de recuperação de senha` |
| `fix` | Correção de um bug ou comportamento incorreto. | `fix: corrigindo cálculo de desconto no carrinho` |
| `refactor` | Alteração interna no código sem mudança de comportamento externo. | `refactor: simplificando método de validação de CPF` |
| `test` | Adição ou modificação de testes automatizados. | `test: adicionando testes unitários para o serviço de pedidos` |
| `docs` | Criação ou atualização de documentação. | `docs: atualizando instruções de instalação no README` |
| `chore` | Tarefas que não alteram código de produção (dependências, configs, scripts, CI/CD). | `chore: atualizando versão do Spring Boot para 3.3` |
| `style` | Ajustes de formatação, espaçamento ou estilo de código sem mudar lógica. | `style: aplicando formatação do Prettier nos arquivos de serviço` |
| `perf` | Melhoria de performance sem alterar comportamento. | `perf: adicionando índice na tabela de transações` |
| `revert` | Reversão de um commit anterior. | `revert: revertendo feat de integração com gateway de pagamento` |
| `ci` | Alterações em arquivos e scripts de integração contínua. | `ci: configurando job de deploy automático no GitHub Actions` |
| `build` | Alterações que afetam o processo de build ou dependências externas. | `build: adicionando dependência do Lombok ao pom.xml` |

---

## Resumo Rápido

```
✅ Branch em inglês     →  feature/user-profile
✅ Commit em português  →  feat: criando perfil do usuário
✅ Commits pequenos e focados
✅ Merge via Pull Request com testes aprovados
❌ Commit direto na main ou production
❌ Merge direto para production
❌ Um commit com alterações em múltiplos módulos não relacionados
```