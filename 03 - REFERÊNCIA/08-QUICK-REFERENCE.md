<!-- markdownlint-disable MD042 -->

# ⚡ Quick Reference - Referência Rápida

[← Voltar ao README](../README.md)

## 🏷️ Prefixos de Commit

```bash
FIX:        # Correção de bug
FEATURE:    # Nova funcionalidade  
REFACTOR:   # Refatoração de código
DOCS:       # Documentação
STYLE:      # Formatação, espaços, etc
TEST:       # Testes
CHORE:      # Tarefas gerais
OPTIMIZE:   # Performance
CONFIG:     # Configurações
RELEASE:    # Nova versão
DEPLOY:     # Deploy/Produção
SECURITY:   # Segurança
```

## 🚀 Comandos Mais Usados

### Básico do Dia a Dia

```bash
git status                    # Ver mudanças
git add .                     # Adicionar tudo
git commit -m "PREFIXO: msg"  # Commitar
git push                      # Enviar
git pull                      # Receber
git log --oneline            # Ver histórico
```

### Branches

```bash
git branch                    # Listar branches
git checkout -b nova-branch   # Criar e mudar
git checkout main            # Mudar para main
git merge outra-branch       # Mergear branch
git branch -d branch-local   # Deletar local
```

### Desfazer

```bash
git reset --soft HEAD~1      # Desfazer commit (mantém mudanças)
git reset --hard HEAD~1      # Desfazer commit (perde mudanças)
git checkout -- arquivo.txt  # Descartar mudanças
git restore arquivo.txt      # Descartar mudanças (novo)
git stash                    # Guardar temporário
git stash pop               # Recuperar stash
```

## 📝 Templates de Commit

### Simples

```bash
git commit -m "PREFIXO: Descrição curta"
```

### Com Detalhes

```bash
git commit -m "PREFIXO: Descrição curta

- Ponto importante 1
- Ponto importante 2
- Ponto importante 3"
```

### Com Issue

```bash
git commit -m "PREFIXO(#123): Descrição curta"
```

## 🔄 Workflow Básico

```bash
# 1. Atualizar main
git checkout main
git pull

# 2. Criar branch
git checkout -b feature/nova

# 3. Fazer mudanças e commitar
git add .
git commit -m "FEATURE: Nova funcionalidade"

# 4. Enviar
git push -u origin feature/nova

# 5. Criar PR no GitHub
```

## 💾 Configuração Inicial

```bash
# Identidade
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"

# Editor
git config --global core.editor "code --wait"

# Aliases úteis
git config --global alias.st "status -sb"
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph"
git config --global alias.undo "reset --soft HEAD~1"
```

## 🆘 Emergências

### "Commitei no branch errado!"

```bash
git checkout branch-correto
git cherry-pick HASH_DO_COMMIT
git checkout branch-errado  
git reset --hard HEAD~1
```

### "Mensagem de commit errada!"

```bash
git commit --amend -m "PREFIXO: Mensagem correta"
```

### "Esqueci de adicionar arquivo!"

```bash
git add arquivo.txt
git commit --amend --no-edit
```

### "Preciso voltar tudo!"

```bash
git reset --hard HEAD
git clean -fd
```

### "Conflito no merge!"

```bash
# Opção 1: Abortar
git merge --abort

# Opção 2: Resolver manual
# Editar arquivo, depois:
git add arquivo.txt
git commit
```

## 📋 Ciclo por Fase

### 🧱 Início do Projeto

```bash
git init
git add .
git commit -m "CHORE: Setup inicial"
git remote add origin URL_DO_REPO
git push -u origin main
```

### ✍️ Desenvolvimento

```bash
git checkout -b feature/nova
git add .
git commit -m "FEATURE: Implementa X"
git push -u origin feature/nova
```

### 🧪 Correção

```bash
git checkout -b fix/bug-critico
git add .
git commit -m "FIX: Corrige erro Y"
git push -u origin fix/bug-critico
```

### 🚀 Release

```bash
git checkout main
git merge develop
git tag -a v1.0.0 -m "RELEASE: Versão 1.0.0"
git push origin main --tags
```

## 📊 Comandos de Análise

```bash
git log --oneline -10        # Últimos 10 commits
git log --author="Nome"      # Por autor
git log --since="2 days"     # Recentes
git diff                     # Mudanças atuais
git diff main..feature       # Entre branches
git blame arquivo.txt        # Quem mudou
```

## 🌿 Gerenciar Branches

```bash
git branch -a                # Todas as branches
git branch -d nome           # Deletar local
git push origin --delete nome # Deletar remota
git fetch --prune            # Limpar refs
git branch --merged          # Branches mergeadas
```

## 🔄 Sincronização

```bash
git remote -v                # Ver remotes
git fetch                    # Buscar mudanças
git pull                     # Buscar + merge
git pull --rebase            # Buscar + rebase
git push                     # Enviar mudanças
git push -f                  # Forçar (CUIDADO!)
```

## 📦 Stash

```bash
git stash                    # Guardar mudanças
git stash list              # Listar stashes
git stash pop               # Aplicar e remover
git stash apply             # Aplicar sem remover
git stash drop              # Deletar stash
```

## 🏷️ Tags

```bash
git tag v1.0.0              # Criar tag
git tag -a v1.0.0 -m "msg"  # Tag anotada
git push origin v1.0.0      # Enviar tag
git push origin --tags      # Enviar todas
```

## ⚠️ Comandos Perigosos

```bash
git reset --hard            # Perde mudanças
git push --force           # Sobrescreve remoto
git clean -fdx             # Remove tudo não versionado
rm -rf .git                # Destrói repositório
```

## 🎯 Fluxo de Decisão Rápido

```bash
Problema?
├── Não commitou? → git checkout -- arquivo
├── Commitou?
│   ├── Não fez push? → git reset --soft HEAD~1
│   └── Fez push? → git revert HEAD
└── Conflito? → Resolver e git add
```

## 📌 Aliases Recomendados

```bash
# Adicionar ao ~/.gitconfig
[alias]
    st = status -sb
    cm = commit -m
    co = checkout
    br = branch -vv
    lg = log --oneline --graph
    last = log -1 HEAD
    undo = reset --soft HEAD~1
    amend = commit --amend --no-edit
    sync = !git pull --rebase && git push
```

## 🔍 Investigação

```bash
git reflog                  # Histórico completo
git log -p arquivo.txt      # Mudanças do arquivo
git show HASH               # Ver commit
git diff HEAD~1             # Comparar com anterior
```

## 💡 Dicas Finais

1. **Commit cedo, commit sempre** - Pequenos e frequentes
2. **Pull antes de trabalhar** - Evita conflitos
3. **Branch para cada feature** - Organização
4. **Mensagens descritivas** - Futuro você agradece
5. **Não commitar senhas** - Use .env e .gitignore
6. **Review antes de push** - git diff
7. **Tags para versões** - Rastreabilidade

## 🎨 .gitignore Essencial

```gitignore
# Dependências
node_modules/
vendor/

# Build
dist/
build/

# Ambiente
.env
.env.local

# IDE
.vscode/
.idea/

# Sistema
.DS_Store
Thumbs.db

# Logs
*.log
```

## 🚦 Status Codes

- `M` - Modified (modificado)
- `A` - Added (adicionado)
- `D` - Deleted (deletado)
- `R` - Renamed (renomeado)
- `C` - Copied (copiado)
- `U` - Updated but unmerged (conflito)
- `?` - Untracked (não rastreado)
- `!` - Ignored (ignorado)

---

**💡 Dica:** Imprima ou favorite esta página para consulta rápida!

[← Anterior: Emergências e Soluções](07-EMERGENCIAS.md) | [↑ Voltar ao Topo](#)

---
