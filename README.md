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

## Boas práticas de commit

Use mensagens claras e objetivas:

```bash
git commit -m "feat: adiciona tela de login"
git commit -m "fix: corrige bug no botão de envio"
git commit -m "docs: atualiza o README"
```
