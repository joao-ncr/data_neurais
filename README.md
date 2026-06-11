# Nome do Projeto

Breve descrição do projeto.

---

## Como clonar o repositório

### Pré-requisitos

- [Git](https://git-scm.com/downloads) instalado na sua máquina
- Acesso ao repositório (ser colaborador)

### Passo a passo

**1. Copie o link do repositório**

No GitHub, clique em **Code → HTTPS** e copie o link.

**2. Clone o repositório**

```bash
git clone https://github.com/usuario/nome-do-repositorio.git
```

**3. Acesse a pasta do projeto**

```bash
cd nome-do-repositorio
```

**4. Crie sua branch de trabalho**

Nunca trabalhe diretamente na `main`. Crie uma branch com um nome descritivo:

```bash
git checkout -b feature/nome-da-sua-feature
```

---

## Fluxo de contribuição

```
1. Crie sua branch        →  git checkout -b feature/sua-feature
2. Faça suas alterações   →  git add . && git commit -m "descrição"
3. Suba a branch          →  git push origin feature/sua-feature
4. Abra um Pull Request   →  pelo GitHub
5. Aguarde aprovação      →  1 aprovação necessária para o merge
```

---

## Regras de proteção da branch `main`

A branch `main` está protegida com as seguintes configurações:

| Regra | Descrição |
|---|---|
| **Require a pull request before merging** | Nenhum commit pode ser enviado diretamente para a `main`. Todo código deve passar por um Pull Request. |
| **Require approvals (1)** | O Pull Request precisa de pelo menos **1 aprovação** antes de ser mergeado. |

> ⚠️ Pull Requests sem aprovação não poderão ser mergeados, mesmo que o autor seja colaborador do repositório.

---

## Boas práticas de commit — Conventional Commits

Este projeto adota o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/), que torna o histórico do repositório legível, padronizado e fácil de navegar.

### Estrutura da mensagem

```
<tipo>(escopo opcional): <descrição curta>

[corpo opcional]

[rodapé opcional]
```

### Tipos disponíveis

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Alterações em documentação |
| `style` | Formatação, espaços, ponto e vírgula (sem mudança de lógica) |
| `refactor` | Refatoração de código sem corrigir bug nem adicionar feature |
| `test` | Adição ou correção de testes |
| `chore` | Tarefas de build, configuração, dependências |
| `perf` | Melhoria de performance |
| `ci` | Mudanças em arquivos de CI/CD |

### Exemplos

```bash
# Funcionalidade nova
git commit -m "feat: adiciona tela de login"

# Funcionalidade com escopo
git commit -m "feat(auth): implementa autenticação com JWT"

# Correção de bug
git commit -m "fix: corrige bug no botão de envio"

# Documentação
git commit -m "docs: atualiza instruções de instalação no README"

# Refatoração
git commit -m "refactor(user): simplifica lógica de validação de e-mail"

# Commit com corpo explicativo
git commit -m "fix(api): corrige timeout nas requisições

O tempo limite estava configurado em 3s, causando falhas em
conexões lentas. Ajustado para 10s."

# Breaking change (mudança que quebra compatibilidade)
git commit -m "feat(api)!: altera formato de resposta dos endpoints

BREAKING CHANGE: o campo 'usuario' foi renomeado para 'user'"
```

### Regras gerais

- Use o **imperativo** na descrição: *"adiciona"*, *"corrige"*, *"remove"* — não *"adicionado"* ou *"adicionando"*
- Descrição com no máximo **72 caracteres**
- Sem letra maiúscula no início e sem ponto final
- Um commit deve representar **uma única mudança lógica**

> 💡 Commits bem escritos facilitam revisões, geração de changelogs e a identificação de bugs no futuro.
