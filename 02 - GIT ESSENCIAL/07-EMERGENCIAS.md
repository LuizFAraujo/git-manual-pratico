# 🚨 Emergências e Soluções

[← Voltar ao README](../README.md)

## 🆘 Problemas Comuns e Soluções Rápidas

### "Commitei no branch errado!"

#### Cenário: Commit na main ao invés de feature branch

```bash
# Solução 1: Mover commit para branch correta
git checkout feature-correta      # Ou criar: git checkout -b feature-correta
git cherry-pick main              # Copia o commit
git checkout main
git reset --hard HEAD~1           # Remove da main

# Solução 2: Se ainda não fez push
git checkout -b feature-correta   # Cria branch com o commit
git checkout main
git reset --hard HEAD~1           # Remove da main
```

### "Mensagem de commit errada!"

#### Último commit

```bash
# Mudar apenas a mensagem
git commit --amend -m "PREFIXO: Mensagem correta"

# Se já fez push (CUIDADO!)
git push --force-with-lease
```

#### Commit mais antigo

```bash
# Rebase interativo dos últimos 3 commits
git rebase -i HEAD~3

# No editor, mude 'pick' para 'reword' no commit desejado
# Salve e feche, então edite a mensagem
```

### "Esqueci de adicionar arquivo no commit!"

```bash
# Adicionar ao último commit
git add arquivo-esquecido.txt
git commit --amend --no-edit

# Se já fez push
git push --force-with-lease
```

### "Preciso desfazer o último commit!"

```bash
# Mantendo as mudanças (volta para staged)
git reset --soft HEAD~1

# Mantendo mudanças (volta para unstaged)
git reset HEAD~1
git reset --mixed HEAD~1

# Descartando mudanças (PERIGOSO!)
git reset --hard HEAD~1
```

### "Deletei arquivo por engano!"

```bash
# Se ainda não commitou
git checkout -- arquivo-deletado.txt
git restore arquivo-deletado.txt

# Se já commitou a deleção
git checkout HEAD~1 -- arquivo-deletado.txt

# Ver em qual commit foi deletado
git log --diff-filter=D --summary | grep delete
```

### "Fiz merge errado!"

```bash
# Se ainda não commitou o merge
git merge --abort

# Se já commitou o merge
git revert -m 1 HEAD  # Cria novo commit desfazendo merge

# Ou resetar (se não fez push)
git reset --hard HEAD~1
```

## 💥 Conflitos de Merge

### Resolver conflitos passo a passo

1. **Identificar arquivos em conflito:**

   ```bash
   git status
   # Mostra: "both modified: arquivo.txt"
   ```

2. **Abrir arquivo e procurar marcadores:**

   ```bash
   <<<<<<< HEAD
   Seu código atual
   =======
   Código da outra branch
   >>>>>>> feature-branch
   ```

3. **Resolver manualmente:**

   - Remova os marcadores
   - Escolha o código correto ou combine ambos
   - Salve o arquivo

4. **Marcar como resolvido:**

   ```bash
   git add arquivo.txt
   git commit
   ```

### Estratégias de resolução

```bash
# Aceitar suas mudanças (current)
git checkout --ours arquivo.txt

# Aceitar mudanças deles (incoming)
git checkout --theirs arquivo.txt

# Abortar merge
git merge --abort

# Ver o arquivo antes do conflito
git show :1:arquivo.txt  # Base comum
git show :2:arquivo.txt  # Sua versão
git show :3:arquivo.txt  # Versão deles
```

## 🔥 Situações Críticas

### "Perdi commits após reset --hard!"

```bash
# Usar reflog para recuperar
git reflog
# Encontre o commit perdido (ex: HEAD@{2})

# Recuperar
git checkout HEAD@{2}
# Ou criar branch com ele
git checkout -b recuperado HEAD@{2}
```

### "Fiz push de informação sensível!"

```bash
# URGENTE: Remover do histórico
# Opção 1: filter-branch (método antigo)
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch arquivo-sensivel.txt" \
  --prune-empty --tag-name-filter cat -- --all

# Opção 2: BFG Repo Cleaner (mais fácil)
# Instalar: https://rtyley.github.io/bfg-repo-cleaner/
bfg --delete-files arquivo-sensivel.txt
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Forçar push
git push --force-with-lease --all
git push --force-with-lease --tags

# IMPORTANTE: Trocar senhas/tokens expostos!
```

### "Branch local e remoto dessincronizados!"

```bash
# Resetar local para match remoto
git fetch origin
git reset --hard origin/main

# Ou forçar remoto para match local (CUIDADO!)
git push --force-with-lease origin main
```

### "Preciso limpar tudo e recomeçar!"

```bash
# Nuclear option - reseta TUDO
git reset --hard HEAD
git clean -fdx

# Ou clonar novamente
cd ..
rm -rf nome-do-projeto
git clone https://github.com/user/repo.git
```

## 🔄 Problemas de Rebase

### "Conflitos durante rebase!"

```bash
# Durante rebase interativo
git rebase main

# Se houver conflitos:
# 1. Resolver conflitos
# 2. Adicionar arquivos
git add .

# Continuar
git rebase --continue

# Ou pular commit problemático
git rebase --skip

# Ou desistir
git rebase --abort
```

### "Rebase deu errado!"

```bash
# Abortar rebase em progresso
git rebase --abort

# Se já completou, usar reflog
git reflog
git reset --hard HEAD@{5}  # Voltar ao estado anterior
```

## 🗑️ Limpeza e Manutenção

### "Repositório muito grande!"

```bash
# Ver tamanho
du -sh .git

# Limpar objetos desnecessários
git gc --aggressive --prune=now

# Remover histórico de arquivo grande
git filter-branch --index-filter \
  'git rm --cached --ignore-unmatch arquivo-grande.zip' HEAD

# Limpar reflog
git reflog expire --expire=now --all
git gc --prune=now --aggressive
```

### "Muitos branches locais antigos!"

```bash
# Listar branches mergeadas
git branch --merged

# Deletar branches mergeadas (exceto main)
git branch --merged | grep -v "\*\|main" | xargs -n 1 git branch -d

# Limpar referências remotas mortas
git remote prune origin
```

## 📝 Stash Perdido

### "Perdi mudanças no stash!"

```bash
# Listar todos os stashes (incluindo dropped)
git fsck --unreachable | grep commit | cut -d" " -f3 | xargs git log --merges --no-walk --grep=WIP

# Ou procurar no reflog
git reflog show --all | grep stash

# Recuperar stash específico
git stash apply stash@{2}
```

## 🔐 Problemas de Permissão

### "Permission denied ao fazer push!"

```bash
# Verificar URL remoto
git remote -v

# Se usando HTTPS, atualizar credenciais
git config --global credential.helper cache

# Se usando SSH, verificar chave
ssh -T git@github.com

# Adicionar chave SSH
ssh-keygen -t ed25519 -C "seu@email.com"
# Adicionar chave pública ao GitHub
```

### "Arquivo aparece modificado mas não mudei nada!"

```bash
# Problema de line endings (Windows/Linux)
git config core.autocrlf true  # Windows
git config core.autocrlf input # Mac/Linux

# Problema de permissões
git config core.filemode false

# Resetar arquivo
git checkout -- arquivo.txt
```

## 🚑 Comandos de Emergência Rápida

### Kit de Sobrevivência

```bash
# "Desfazer tudo que fiz"
git reset --hard HEAD
git clean -fd

# "Voltar arquivo específico"
git checkout HEAD -- arquivo.txt

# "Ver o que mudou"
git diff

# "Guardar mudanças temporariamente"
git stash

# "Recuperar mudanças guardadas"
git stash pop

# "Abortar operação em andamento"
git merge --abort
git rebase --abort
git cherry-pick --abort

# "Ver histórico de tudo"
git reflog

# "Panic! Clonar tudo de novo"
cd .. && rm -rf projeto && git clone URL
```

## 📊 Diagnóstico

### Comandos para investigar problemas

```bash
# Ver estado detalhado
git status -sb

# Ver configurações
git config --list

# Ver remotes
git remote -v

# Ver branches e tracking
git branch -vv

# Ver log com gráfico
git log --oneline --graph --all

# Ver diferenças
git diff HEAD

# Verificar integridade
git fsck

# Ver tamanho do repo
git count-objects -vH
```

## 💡 Prevenção de Problemas

### Configurações recomendadas

```bash
# Evitar push acidental para main
git config --global push.default current

# Rebase por padrão no pull
git config --global pull.rebase true

# Autocompletar comandos
git config --global help.autocorrect 1

# Cores no terminal
git config --global color.ui auto

# Editor padrão
git config --global core.editor "code --wait"
```

### Aliases de segurança

```bash
# Alias para comandos perigosos
git config --global alias.unstage "reset HEAD --"
git config --global alias.undo "reset --soft HEAD~1"
git config --global alias.recommit "commit --amend --no-edit"
```

## 🎯 Fluxograma de Decisão

```bash
Problema com Git?
├── Ainda não commitou?
│   ├── Desfazer mudanças → git checkout -- arquivo
│   └── Guardar mudanças → git stash
├── Já commitou?
│   ├── Não fez push?
│   │   ├── Desfazer commit → git reset --soft HEAD~1
│   │   └── Editar commit → git commit --amend
│   └── Já fez push?
│       ├── Criar commit contrário → git revert
│       └── EMERGÊNCIA → git push --force-with-lease
└── Conflito?
    ├── Merge → Resolver e git add
    ├── Rebase → Resolver e git rebase --continue
    └── Desistir → git [merge|rebase] --abort
```

---

[← Anterior: Branches e Fluxo](06-BRANCHES-FLUXO.md) | [Próximo: Quick Reference →](08-QUICK-REFERENCE.md)

---
