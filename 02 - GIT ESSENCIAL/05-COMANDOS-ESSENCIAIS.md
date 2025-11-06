# ⚡ Comandos Git Essenciais

[← Voltar ao README](../README.md)

## 🚀 Configuração Inicial

### Primeira vez usando Git

```bash
# Configurar nome (obrigatório)
git config --global user.name "Seu Nome"

# Configurar email (obrigatório)
git config --global user.email "seu@email.com"

# Configurar editor padrão
git config --global core.editor "code --wait"  # VS Code
git config --global core.editor "vim"          # Vim
git config --global core.editor "nano"         # Nano

# Ver todas as configurações
git config --list

# Ver configuração específica
git config user.name
```

## 📁 Iniciando Repositório

### Criar novo repositório

```bash
# Iniciar repositório na pasta atual
git init

# Iniciar repositório em nova pasta
git init nome-do-projeto
```

### Clonar repositório existente

```bash
# Clone básico
git clone https://github.com/usuario/repositorio.git

# Clone em pasta específica
git clone https://github.com/usuario/repositorio.git minha-pasta

# Clone de branch específica
git clone -b develop https://github.com/usuario/repositorio.git

# Clone raso (só último commit)
git clone --depth 1 https://github.com/usuario/repositorio.git
```

## 📊 Status e Informações

### Ver estado atual

```bash
# Status completo
git status

# Status resumido
git status -s
git status --short

# Status com branch info
git status -sb
```

### Ver histórico

```bash
# Log básico
git log

# Log resumido (uma linha por commit)
git log --oneline

# Log com gráfico
git log --graph

# Log decorado
git log --decorate

# Combinar opções
git log --oneline --graph --decorate

# Últimos N commits
git log -5

# Commits de um arquivo
git log arquivo.txt

# Commits por autor
git log --author="Nome"

# Commits por data
git log --since="2 weeks ago"
git log --after="2024-01-01"
git log --before="2024-12-31"
```

## ➕ Adicionando Mudanças

### Adicionar ao stage

```bash
# Adicionar arquivo específico
git add arquivo.txt

# Adicionar múltiplos arquivos
git add arquivo1.txt arquivo2.js

# Adicionar todos os arquivos
git add .
git add -A
git add --all

# Adicionar por extensão
git add *.js

# Adicionar pasta
git add src/

# Adicionar interativamente
git add -i
git add --interactive

# Adicionar partes do arquivo
git add -p arquivo.txt
git add --patch arquivo.txt
```

## 💾 Fazendo Commits

### Commit básico

```bash
# Commit com mensagem
git commit -m "FEATURE: Adiciona nova funcionalidade"

# Commit abrindo editor
git commit

# Commit pulando stage (arquivos rastreados)
git commit -am "FIX: Corrige bug"

# Commit vazio (útil para triggers)
git commit --allow-empty -m "CHORE: Trigger deploy"
```

### Corrigindo commits

```bash
# Alterar último commit
git commit --amend -m "FEATURE: Nova mensagem"

# Adicionar arquivo ao último commit
git add arquivo-esquecido.txt
git commit --amend --no-edit

# Mudar autor do último commit
git commit --amend --author="Nome <email@example.com>"
```

## 🌿 Branches

### Gerenciar branches

```bash
# Listar branches locais
git branch

# Listar todas as branches (locais e remotas)
git branch -a

# Listar branches remotas
git branch -r

# Criar branch
git branch nome-branch

# Criar e mudar para branch
git checkout -b nome-branch
git switch -c nome-branch   # Novo comando

# Mudar de branch
git checkout nome-branch
git switch nome-branch      # Novo comando

# Renomear branch atual
git branch -m novo-nome

# Renomear outra branch
git branch -m nome-antigo nome-novo

# Deletar branch local
git branch -d nome-branch   # Safe delete
git branch -D nome-branch   # Force delete

# Deletar branch remota
git push origin --delete nome-branch
```

## 🔄 Sincronização

### Remote (origem)

```bash
# Ver remotes
git remote
git remote -v

# Adicionar remote
git remote add origin https://github.com/usuario/repo.git

# Remover remote
git remote remove origin

# Renomear remote
git remote rename origin upstream

# Mudar URL do remote
git remote set-url origin https://github.com/usuario/novo-repo.git
```

### Push (enviar)

```bash
# Push simples
git push

# Push primeira vez
git push -u origin main
git push --set-upstream origin main

# Push forçado (CUIDADO!)
git push --force
git push -f

# Push forçado seguro
git push --force-with-lease

# Push de todas as branches
git push --all

# Push com tags
git push --tags
```

### Pull (receber)

```bash
# Pull simples
git pull

# Pull de branch específica
git pull origin develop

# Pull com rebase
git pull --rebase

# Pull forçado (sobrescrever local)
git fetch --all
git reset --hard origin/main
```

### Fetch (buscar sem merge)

```bash
# Fetch simples
git fetch

# Fetch de remote específico
git fetch origin

# Fetch de todas as remotes
git fetch --all

# Fetch com prune (limpa branches deletadas)
git fetch --prune
git fetch -p
```

## 🔀 Merge e Rebase

### Merge

```bash
# Merge de branch
git merge nome-branch

# Merge sem fast-forward
git merge --no-ff nome-branch

# Merge squash (juntar commits)
git merge --squash nome-branch

# Abortar merge em conflito
git merge --abort
```

### Rebase

```bash
# Rebase simples
git rebase main

# Rebase interativo
git rebase -i HEAD~3

# Continuar rebase após resolver conflitos
git rebase --continue

# Pular commit durante rebase
git rebase --skip

# Abortar rebase
git rebase --abort
```

## ↩️ Desfazendo Mudanças

### Descartar mudanças

```bash
# Descartar mudanças não staged
git checkout -- arquivo.txt
git restore arquivo.txt           # Novo comando

# Descartar todas as mudanças não staged
git checkout -- .
git restore .

# Remover do stage
git reset HEAD arquivo.txt
git restore --staged arquivo.txt  # Novo comando
```

### Reset

```bash
# Soft reset (mantém mudanças)
git reset --soft HEAD~1

# Mixed reset (default, unstage mudanças)
git reset HEAD~1
git reset --mixed HEAD~1

# Hard reset (PERDE mudanças)
git reset --hard HEAD~1

# Reset para commit específico
git reset --hard abc123
```

### Revert (criar commit contrário)

```bash
# Reverter último commit
git revert HEAD

# Reverter commit específico
git revert abc123

# Reverter sem criar commit
git revert -n HEAD
git revert --no-commit HEAD
```

## 📦 Stash (Armazenamento Temporário)

### Guardar mudanças

```bash
# Stash simples
git stash

# Stash com mensagem
git stash save "Trabalho em progresso"

# Stash incluindo untracked
git stash -u
git stash --include-untracked

# Stash só staged
git stash --staged
```

### Recuperar stash

```bash
# Listar stashes
git stash list

# Aplicar último stash
git stash apply

# Aplicar stash específico
git stash apply stash@{2}

# Aplicar e remover stash
git stash pop

# Ver conteúdo do stash
git stash show
git stash show -p    # Com diff

# Deletar stash
git stash drop stash@{1}

# Limpar todos os stashes
git stash clear
```

## 🏷️ Tags

### Criar tags

```bash
# Tag leve
git tag v1.0.0

# Tag anotada
git tag -a v1.0.0 -m "Versão 1.0.0"

# Tag em commit específico
git tag v1.0.0 abc123
```

### Gerenciar tags

```bash
# Listar tags
git tag
git tag -l "v1.*"

# Ver detalhes da tag
git show v1.0.0

# Deletar tag local
git tag -d v1.0.0

# Deletar tag remota
git push origin --delete v1.0.0

# Push de tags
git push origin v1.0.0      # Tag específica
git push origin --tags      # Todas as tags
```

## 🔍 Diff (Diferenças)

### Ver mudanças

```bash
# Mudanças não staged
git diff

# Mudanças staged
git diff --staged
git diff --cached

# Diferença entre branches
git diff main..develop

# Diferença entre commits
git diff abc123..def456

# Apenas nomes dos arquivos
git diff --name-only

# Estatísticas
git diff --stat

# Ignorar espaços em branco
git diff -w
```

## 🔍 Blame e Busca

### Blame (quem mudou)

```bash
# Ver quem mudou cada linha
git blame arquivo.txt

# Blame com limite de linhas
git blame -L 10,20 arquivo.txt
```

### Buscar em commits

```bash
# Buscar em mensagens de commit
git log --grep="palavra"

# Buscar em código
git grep "função"

# Buscar em código específico
git grep "função" -- '*.js'
```

## 🧹 Limpeza

### Limpar arquivos não rastreados

```bash
# Ver o que será removido
git clean -n
git clean --dry-run

# Remover arquivos não rastreados
git clean -f

# Remover arquivos e diretórios
git clean -fd

# Incluir arquivos ignorados
git clean -fdx
```

### Garbage collection

```bash
# Otimizar repositório
git gc

# Otimização agressiva
git gc --aggressive
```

## 📌 Aliases Úteis

### Criar aliases

```bash
# Status resumido
git config --global alias.st "status -sb"

# Commit rápido
git config --global alias.cm "commit -m"

# Log bonito
git config --global alias.lg "log --oneline --graph --decorate"

# Último commit
git config --global alias.last "log -1 HEAD"

# Desfazer
git config --global alias.undo "reset --soft HEAD~1"

# Branches com mais info
git config --global alias.br "branch -vv"
```

### Usar aliases

```bash
git st                # git status -sb
git cm "Mensagem"     # git commit -m "Mensagem"
git lg                # git log --oneline --graph --decorate
git last              # git log -1 HEAD
git undo              # git reset --soft HEAD~1
```

## 🆘 Comandos de Emergência

### "Desfazer tudo!"

```bash
# Voltar ao estado do último commit
git reset --hard HEAD
git clean -fd
```

### "Pegar arquivo de outra branch"

```bash
git checkout outra-branch -- arquivo.txt
```

### "Remover arquivo do histórico"

```bash
git filter-branch --tree-filter 'rm -f senha.txt' HEAD
```

### "Recuperar commit perdido"

```bash
# Ver histórico de referências
git reflog

# Recuperar commit
git checkout abc123
```

---

[← Anterior: Estrutura das Mensagens](04-ESTRUTURA-MENSAGEM.md) | [Próximo: Branches e Fluxo →](06-BRANCHES-FLUXO.md)

---
