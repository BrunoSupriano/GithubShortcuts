# Git — Criar Repo e Commitar Remotamente pelo Terminal

---

## 0. Instalação dos programas necessários

```bash
winget install Git.Git
```

```bash
winget install GitHub.cli
```

> **Fechar e reabrir o terminal** após cada instalação para o PATH atualizar.

Verificar se instalou corretamente:

```bash
git --version
```

```bash
gh --version
```

Autenticar no GitHub:

```bash
gh auth login
```

Selecione: GitHub.com → HTTPS → Login with a web browser.

Configurar branch padrão como `main` (rodar uma única vez):

```bash
git config --global init.defaultBranch main
```

---

## 1. Inicializar o repositório local

```bash
git init
```

## 2. Adicionar arquivos ao stage

```bash
git add .
```

## 3. Fazer o primeiro commit

```bash
git commit -m "Primeiro Commit"
```

## 4. Renomear branch para `main`

```bash
git branch -M main
```

> Obrigatório se o `git init` criou a branch como `master`. O `-M` força a renomeação.

## 5. Criar o repositório remoto no GitHub

**Público:**

```bash
gh repo create NOME-DO-REPO --public --source=. --remote=origin
```

**Privado:**

```bash
gh repo create NOME-DO-REPO --private --source=. --remote=origin
```

## 6. Enviar para o GitHub

```bash
git push -u origin main
```

## 7. Abrir o repositório no navegador

```bash
gh browse
```

---

## Fluxo completo (copiar e colar)

```bash
git init
git add .
git commit -m "Primeiro Commit"
git branch -M main
gh repo create NOME-DO-REPO --public --source=. --remote=origin
git push -u origin main
gh browse
```

---

## Solução de erros comuns

### Push rejeitado — remote tem commits que você não tem

```
! [rejected] main -> main (fetch first)
```

**Por que acontece:** o repositório remoto já tem commits que não existem no seu local (ex: README, .gitignore ou LICENSE criados pelo GitHub na hora de criar o repo, ou commits de outro colaborador). O Git recusa o push porque você perderia esse conteúdo.

**Solução:**

```bash
git pull origin main --allow-unrelated-histories
```

> A flag `--allow-unrelated-histories` é necessária quando o histórico local e o remoto não têm nenhum commit em comum (foram criados separadamente). O Git faz um merge juntando os dois históricos.

Se abrir o editor Vim para mensagem de merge, digite `:wq` e Enter para salvar e sair. Depois:

```bash
git push -u origin main
```

### Branch `master` ao invés de `main`

```
error: src refspec main does not match any
```

**Por que acontece:** o `git init` criou a branch como `master`, mas você tentou dar push em `main` que não existe.

**Solução:**

```bash
git branch -M main
git push -u origin main
```

---

## Comandos úteis do dia a dia

| Ação | Comando |
|---|---|
| Ver status | `git status` |
| Ver histórico | `git log --oneline` |
| Adicionar tudo e commitar | `git add . && git commit -m "mensagem"` |
| Enviar alterações | `git push` |
| Puxar alterações | `git pull` |
| Criar branch | `git checkout -b nome-da-branch` |
| Trocar de branch | `git checkout nome-da-branch` |
| Merge de branch | `git merge nome-da-branch` |
| Ver remotes | `git remote -v` |
| Clonar repo existente | `git clone URL` |
| Abrir repo no navegador | `gh browse` |
