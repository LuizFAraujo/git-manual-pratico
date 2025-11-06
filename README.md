<!-- markdownlint-disable MD013 MD029 -->

# 🚀 Git - Manual Prático

Guia prático de Git com foco em commits semânticos. Prefixos padronizados, exemplos e comandos essenciais para o dia a dia.

## 📌 Sobre este Repositório

Este manual foi criado para ser uma referência rápida e prática sobre Git, com foco especial em **commits semânticos** e **convenções de mensagens**. Ideal para desenvolvedores que buscam padronizar seus commits e dominar os comandos essenciais do Git.

### ✨ O que você vai encontrar

- **Prefixos Semânticos** padronizados (FIX, FEATURE, DOCS, etc.)
- **Workflow organizado** por fases do projeto
- **Exemplos práticos** de mensagens de commit
- **Comandos Git essenciais** para o dia a dia
- **Soluções rápidas** para problemas comuns
- **Guia de referência rápida** (cheat sheet)

## 📚 Conteúdo do Manual

### 🎯 Commits Semânticos (Foco Principal)

1. **[📋 Prefixos Semânticos](01%20-%20COMMITS%20SEMÂNTICOS/01-PREFIXOS-SEMANTICOS.md)**
   - Prefixos padrão e quando usar cada um

2. **[🔄 Workflow por Fases](01%20-%20COMMITS%20SEMÂNTICOS/02-WORKFLOW-FASES.md)**
   - Como organizar commits em cada fase do projeto

3. **[💡 Exemplos de Commits](01%20-%20COMMITS%20SEMÂNTICOS/03-EXEMPLOS-COMMITS.md)**
   - Exemplos práticos para cada tipo de prefixo

4. **[📝 Estrutura das Mensagens](01%20-%20COMMITS%20SEMÂNTICOS/04-ESTRUTURA-MENSAGEM.md)**
   - Como escrever mensagens claras e profissionais

### 🛠️ Git Essencial

5. **[⚡ Comandos Essenciais](02%20-%20GIT%20ESSENCIAL/05-COMANDOS-ESSENCIAIS.md)**
   - Comandos básicos e intermediários do dia a dia

6. **[🌳 Branches e Fluxo](02%20-%20GIT%20ESSENCIAL/06-BRANCHES-FLUXO.md)**
   - Trabalho com branches, merge e fluxos (Git Flow, GitHub Flow)

7. **[🚨 Emergências e Soluções](02%20-%20GIT%20ESSENCIAL/07-EMERGENCIAS.md)**
   - Troubleshooting e como resolver problemas comuns

### 📖 Referência

8. **[⚡ Quick Reference](03%20-%20REFERÊNCIA/08-QUICK-REFERENCE.md)**
   - Guia de consulta rápida (cheat sheet)

9. **[🔧 .gitignore Universal](03%20-%20REFERÊNCIA/.gitignore)**
   - Template completo para múltiplos projetos

## 🎓 Como Usar Este Manual

### Para Iniciantes

1. Comece pelo [Comandos Essenciais](02%20-%20GIT%20ESSENCIAL/05-COMANDOS-ESSENCIAIS.md)
2. Depois veja [Prefixos Semânticos](01%20-%20COMMITS%20SEMÂNTICOS/01-PREFIXOS-SEMANTICOS.md)
3. Pratique com os [Exemplos](01%20-%20COMMITS%20SEMÂNTICOS/03-EXEMPLOS-COMMITS.md)

### Para Consulta Rápida

- Use o [Quick Reference](03%20-%20REFERÊNCIA/08-QUICK-REFERENCE.md) como cheat sheet
- Consulte [Emergências](02%20-%20GIT%20ESSENCIAL/07-EMERGENCIAS.md) quando tiver problemas

### Para Padronização em Equipe

- Foque nos [Prefixos](01%20-%20COMMITS%20SEMÂNTICOS/01-PREFIXOS-SEMANTICOS.md) e [Workflow](01%20-%20COMMITS%20SEMÂNTICOS/02-WORKFLOW-FASES.md)
- Compartilhe os [Exemplos](01%20-%20COMMITS%20SEMÂNTICOS/03-EXEMPLOS-COMMITS.md) com a equipe

## 🔍 Exemplo Rápido

```bash
# Commit semântico bem estruturado
git commit -m "FEATURE: Implementa sistema de autenticação

- Adiciona login com JWT
- Valida tokens no backend
- Implementa refresh token"
```

## 🌐 Referências e Documentações

### 📘 Commits Semânticos

- [Conventional Commits](https://www.conventionalcommits.org/pt-br/) - Especificação oficial
- [Semantic Versioning](https://semver.org/lang/pt-BR/) - Versionamento semântico
- [Angular Commit Guidelines](https://github.com/angular/angular/blob/main/CONTRIBUTING.md) - Guia do Angular
- [Karma Runner Convention](http://karma-runner.github.io/6.4/dev/git-commit-msg.html) - Convenção Karma

### 📗 Git Oficial

- [Git Documentation](https://git-scm.com/doc) - Documentação oficial
- [Pro Git Book](https://git-scm.com/book/pt-br/v2) - Livro completo (PT-BR)
- [GitHub Docs](https://docs.github.com) - Documentação do GitHub
- [GitLab Docs](https://docs.gitlab.com) - Documentação do GitLab

### 📙 Tutoriais e Guias

- [Atlassian Git Tutorial](https://www.atlassian.com/git) - Tutorial completo
- [GitHub Learning Lab](https://github.com/apps/github-learning-lab/) - Aprendizado interativo
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf) - PDF de referência
- [Oh My Git!](https://ohmygit.org/) - Jogo para aprender Git

### 🔧 Ferramentas Úteis

#### CLI Tools

- [Commitizen](https://github.com/commitizen/cz-cli) - CLI para commits padronizados
- [Commitlint](https://github.com/conventional-changelog/commitlint) - Validação de mensagens
- [Husky](https://github.com/typicode/husky) - Git hooks facilitados
- [Git Flow](https://github.com/nvie/gitflow) - Extensão para Git Flow

#### GUI Tools

- [GitKraken](https://www.gitkraken.com/) - Interface visual completa
- [Sourcetree](https://www.sourcetreeapp.com/) - Gratuito da Atlassian
- [GitHub Desktop](https://desktop.github.com/) - Oficial do GitHub
- [Fork](https://git-fork.com/) - Cliente Git rápido e amigável

#### VS Code Extensions

- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - Superpoderes do Git no VS Code
- [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph) - Visualização de branches
- [Conventional Commits](https://marketplace.visualstudio.com/items?itemName=vivaxy.vscode-conventional-commits) - Helper para commits

## 💻 Configuração Inicial Recomendada

```bash
# Configurar identidade
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"

# Configurar editor padrão
git config --global core.editor "code --wait"  # VS Code

# Aliases úteis
git config --global alias.st "status -sb"
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --decorate"
```

## 🤝 Contribuindo

Encontrou um erro ou tem uma sugestão? Sinta-se à vontade para:

1. Abrir uma [Issue](https://github.com/LuizFAraujo/git-manual-pratico/issues)
2. Fazer um Fork e enviar um Pull Request

## 👨‍💻 Autor

- **Luiz F Araujo** &nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp; GitHub: [@LuizFAraujo](https://github.com/LuizFAraujo)

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](04%20-%20LICENSE//LICENSE) para mais detalhes.

---

⭐ **Dica:** Marque este repositório com uma estrela para referência futura!

🔖 **Tags:** `git` `commits-semanticos` `tutorial` `guia-pratico` `português` `desenvolvimento`

---
