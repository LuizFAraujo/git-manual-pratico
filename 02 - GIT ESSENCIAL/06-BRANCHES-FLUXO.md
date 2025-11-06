<!-- markdownlint-disable MD024 -->

# 🌳 Branches e Fluxo de Trabalho

[← Voltar ao README](../README.md)

## 🌿 Conceitos de Branches

### O que são branches?

Branches são linhas independentes de desenvolvimento que permitem trabalhar em features, correções ou experimentos sem afetar o código principal.

```bash
main ──●──●──●──●──●──●
            ╲
     feature ●──●──●
                   ╲
                    ●── merge
```

## 📋 Nomenclatura de Branches

### Padrões Comuns

| Tipo | Formato | Exemplo |
|------|---------|---------|
| Feature | `feature/descricao` | `feature/login-social` |
| Bugfix | `fix/descricao` ou `bugfix/descricao` | `fix/validacao-email` |
| Hotfix | `hotfix/descricao` | `hotfix/security-patch` |
| Release | `release/versao` | `release/1.2.0` |
| Docs | `docs/descricao` | `docs/api-update` |
| Test | `test/descricao` | `test/integration` |
| Refactor | `refactor/descricao` | `refactor/auth-module` |

### Com Issues/Tickets

```bash
feature/JIRA-123-descricao
fix/GH-456-correcao-bug
feature/789-nova-funcionalidade
```

## 🔄 Comandos de Branches

### Criar e Navegar

```bash
# Criar branch
git branch feature/nova

# Criar e mudar
git checkout -b feature/nova
git switch -c feature/nova    # Novo comando

# Mudar de branch
git checkout main
git switch main               # Novo comando

# Voltar para branch anterior
git checkout -
git switch -
```

### Listar e Informações

```bash
# Branches locais
git branch

# Todas as branches
git branch -a

# Com último commit
git branch -v

# Com tracking info
git branch -vv

# Branches mergeadas
git branch --merged

# Branches não mergeadas
git branch --no-merged
```

### Gerenciar Branches

```bash
# Renomear branch atual
git branch -m novo-nome

# Deletar branch local
git branch -d feature/completa      # Apenas se mergeada
git branch -D feature/incompleta    # Forçar

# Deletar branch remota
git push origin --delete feature/antiga
```

## 🎯 Git Flow

### Estrutura

```bash
main        ●──────●─────────────●──────────●
             ╲     ╱             ╱          ╱
develop       ●──●──●──●──●──●──●──●──●──●──●
               ╲   ╱ ╲     ╱ ╲           ╱
feature         ●─●   ●───●   ●─────────●
                       ╲   ╱
hotfix                  ●─●
```

### Branches Principais

- **main/master**: Código em produção
- **develop**: Desenvolvimento integrado

### Branches de Suporte

- **feature/**: Novas funcionalidades
- **release/**: Preparação de release
- **hotfix/**: Correções urgentes em produção

### Workflow Git Flow

#### 1. Nova Feature

```bash
# Criar da develop
git checkout develop
git checkout -b feature/nova-funcionalidade

# Trabalhar na feature
git add .
git commit -m "FEATURE: Implementa nova funcionalidade"

# Finalizar feature
git checkout develop
git merge --no-ff feature/nova-funcionalidade
git branch -d feature/nova-funcionalidade
```

#### 2. Release

```bash
# Criar da develop
git checkout develop
git checkout -b release/1.2.0

# Ajustes finais
git commit -m "RELEASE: Prepara versão 1.2.0"

# Finalizar release
git checkout main
git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Versão 1.2.0"

git checkout develop
git merge --no-ff release/1.2.0
git branch -d release/1.2.0
```

#### 3. Hotfix

```bash
# Criar da main
git checkout main
git checkout -b hotfix/correcao-critica

# Corrigir
git commit -m "HOTFIX: Corrige vulnerabilidade crítica"

# Finalizar hotfix
git checkout main
git merge --no-ff hotfix/correcao-critica
git tag -a v1.2.1 -m "Versão 1.2.1"

git checkout develop
git merge --no-ff hotfix/correcao-critica
git branch -d hotfix/correcao-critica
```

### Instalação Git Flow

```bash
# macOS
brew install git-flow

# Ubuntu/Debian
apt-get install git-flow

# Windows (Git Bash)
# Já vem incluído
```

### Comandos Git Flow

```bash
# Inicializar
git flow init

# Features
git flow feature start nova-feature
git flow feature finish nova-feature
git flow feature publish nova-feature
git flow feature pull origin nova-feature

# Releases
git flow release start 1.2.0
git flow release finish 1.2.0
git flow release publish 1.2.0

# Hotfixes
git flow hotfix start 1.2.1
git flow hotfix finish 1.2.1
```

## 🐙 GitHub Flow (Simplificado)

### Estrutura

```bash
main ──●──●──●──●──●──●──●
        ╲     ╱ ╲     ╱
feature  ●───●   ●───●
```

### Workflow

1. **Criar branch da main:**

   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/minha-feature
   ```

2. **Desenvolver e commitar:**

   ```bash
   git add .
   git commit -m "FEATURE: Adiciona funcionalidade"
   ```

3. **Push para GitHub:**

   ```bash
   git push -u origin feature/minha-feature
   ```

4. **Criar Pull Request**
   - Via interface do GitHub
   - Code review
   - Testes automatizados

5. **Merge após aprovação:**

   ```bash
   # Feito via GitHub ou:
   git checkout main
   git merge feature/minha-feature
   git push origin main
   ```

## 🔀 Estratégias de Merge

### 1. Fast-Forward

```bash
git merge feature --ff
```

```bash
main:    A──B
             ╲
feature:      C──D

Resultado:
main:    A──B──C──D
```

### 2. No Fast-Forward

```bash
git merge feature --no-ff
```

```bash
main:    A──B──────M
             ╲    ╱
feature:      C──D

Resultado: Cria commit de merge
```

### 3. Squash

```bash
git merge feature --squash
```

```bash
main:    A──B──S
             ╲
feature:      C──D

Resultado: Junta todos os commits em um
```

### 4. Rebase

```bash
git rebase main
```

```bash
main:    A──B──E
             ╲
feature:      C──D

Resultado:
main:    A──B──E──C'──D'
```

## 🔧 Trabalhando com Branches Remotas

### Tracking

```bash
# Criar branch local que rastreia remota
git checkout -b feature origin/feature
git checkout --track origin/feature

# Definir upstream
git branch --set-upstream-to=origin/feature
git branch -u origin/feature

# Ver tracking
git branch -vv
```

### Sincronização

```bash
# Atualizar branch com remota
git pull origin feature

# Atualizar com rebase
git pull --rebase origin feature

# Push de nova branch
git push -u origin feature

# Atualizar todas as branches remotas
git fetch --all
```

### Limpeza

```bash
# Limpar referências de branches deletadas
git fetch --prune
git remote prune origin

# Deletar branches locais que foram mergeadas
git branch --merged | grep -v "\*\|main\|develop" | xargs -n 1 git branch -d

# Ver branches órfãs (sem remota)
git branch -vv | grep ': gone]'
```

## 📊 Comparação de Fluxos

| Aspecto | Git Flow | GitHub Flow | GitLab Flow |
|---------|----------|-------------|-------------|
| Complexidade | Alta | Baixa | Média |
| Branches principais | main, develop | main | main, production |
| Features | Da develop | Da main | Da main |
| Releases | Branch release | Tags | Branch production |
| Hotfixes | Branch hotfix | Da main | Cherry-pick |
| Deploy | Da main | Da main | Da production |
| Indicado para | Releases planejadas | Deploy contínuo | Ambientes múltiplos |

## 🏆 Boas Práticas

### ✅ FAÇA

1. **Delete branches após merge**
2. **Use nomes descritivos**
3. **Mantenha branches curtas** (vida útil)
4. **Sincronize frequentemente**
5. **Faça rebase antes de merge** (opcional)

### ❌ EVITE

1. **Branches de longa duração**
2. **Commits diretos na main**
3. **Force push em branches compartilhadas**
4. **Nomes genéricos** (test, fix, update)
5. **Múltiplas features na mesma branch**

## 🔄 Resolução de Conflitos

### Durante merge

```bash
# Tentar merge
git merge feature

# Se houver conflitos:
# 1. Editar arquivos conflitantes
# 2. Procurar por <<<<, ====, >>>>
# 3. Resolver manualmente

# Marcar como resolvido
git add arquivo-resolvido.txt

# Continuar merge
git commit
```

### Durante rebase

```bash
# Tentar rebase
git rebase main

# Se houver conflitos:
# 1. Resolver conflitos
# 2. Adicionar arquivos

git add arquivo-resolvido.txt

# Continuar rebase
git rebase --continue

# Ou pular commit
git rebase --skip

# Ou abortar
git rebase --abort
```

## 📝 Exemplo Completo de Workflow

### Desenvolvimento de Feature

```bash
# 1. Atualizar main
git checkout main
git pull origin main

# 2. Criar feature branch
git checkout -b feature/sistema-pagamento

# 3. Desenvolver
echo "código" > pagamento.js
git add pagamento.js
git commit -m "FEATURE: Adiciona módulo de pagamento"

echo "mais código" >> pagamento.js
git add pagamento.js
git commit -m "FEATURE: Implementa validação de cartão"

# 4. Atualizar com main
git fetch origin
git rebase origin/main

# 5. Push
git push -u origin feature/sistema-pagamento

# 6. Criar PR/MR no GitHub/GitLab

# 7. Após aprovação e merge
git checkout main
git pull origin main
git branch -d feature/sistema-pagamento
```

## 🚀 Comandos Avançados

### Cherry-pick (copiar commits)

```bash
# Copiar commit específico
git cherry-pick abc123

# Copiar range
git cherry-pick abc123..def456

# Sem commitar
git cherry-pick -n abc123
```

### Bisect (encontrar bug)

```bash
# Iniciar
git bisect start
git bisect bad                  # Atual tem bug
git bisect good v1.0.0          # Versão sem bug

# Git vai navegando, você testa e marca:
git bisect good  # ou
git bisect bad

# Quando encontrar:
git bisect reset
```

---

[← Anterior: Comandos Essenciais](05-COMANDOS-ESSENCIAIS.md) | [Próximo: Emergências e Soluções →](07-EMERGENCIAS.md)

---
