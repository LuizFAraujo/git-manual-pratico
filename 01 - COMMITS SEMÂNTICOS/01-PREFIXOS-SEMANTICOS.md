# 📋 Prefixos Semânticos

[← Voltar ao README](../README.md)

## 🎯 Os 12 Prefixos Padrão

| Prefixo | Descrição | Quando Usar | Emoji |
|---------|-----------|-------------|-------|
| `FIX` | Correção de bugs | Corrigir erros no código, bugs reportados ou comportamentos inesperados | 🐛 |
| `FEATURE` | Nova funcionalidade | Adicionar novos recursos, funcionalidades ou capacidades ao sistema | ✨ |
| `REFACTOR` | Refatoração de código | Melhorar código sem alterar comportamento externo | ♻️ |
| `DOCS` | Documentação | Mudanças em documentação, comentários ou README | 📚 |
| `STYLE` | Formatação e estilo | Alterações que não afetam lógica (espaços, formatação, ponto e vírgula) | 🎨 |
| `TEST` | Testes | Adicionar, corrigir ou modificar testes | 🧪 |
| `CHORE` | Tarefas gerais | Manutenção, dependências, configurações menores | 🔧 |
| `OPTIMIZE` | Otimização | Melhorias de performance e desempenho | ⚡ |
| `CONFIG` | Configuração | Alterações em arquivos de configuração (webpack, eslint, docker, env) | ⚙️ |
| `RELEASE` | Lançamento | Preparação para nova versão ou release | 🚀 |
| `DEPLOY` | Implantação | Ajustes relacionados ao processo de deployment | 📦 |
| `SECURITY` | Segurança | Correções de vulnerabilidades ou melhorias de segurança | 🔒 |

## 📝 Formato Padrão

```bash
PREFIXO: Descrição curta e clara (máximo 50 caracteres)

[Corpo opcional com mais detalhes]
[Pode ter múltiplas linhas]

[Rodapé opcional com referências]
```

## 🎯 Detalhamento de Cada Prefixo

### 🐛 FIX

**Use quando:** Corrigir bugs, erros ou comportamentos incorretos

```bash
FIX: Corrige cálculo de desconto no carrinho
FIX: Resolve erro de login com email inválido
FIX: Corrige loop infinito na busca de produtos
```

### ✨ FEATURE

**Use quando:** Adicionar novas funcionalidades ao sistema

```bash
FEATURE: Adiciona autenticação de dois fatores
FEATURE: Implementa carrinho de compras
FEATURE: Cria dashboard de analytics
```

### ♻️ REFACTOR

**Use quando:** Melhorar código sem mudar comportamento

```bash
REFACTOR: Extrai lógica de validação para helpers
REFACTOR: Simplifica estrutura de componentes
REFACTOR: Remove código duplicado
```

### 📚 DOCS

**Use quando:** Atualizar qualquer documentação

```bash
DOCS: Atualiza instruções de instalação
DOCS: Adiciona exemplos de uso da API
DOCS: Corrige typos no README
```

### 🎨 STYLE

**Use quando:** Fazer mudanças cosméticas no código

```bash
STYLE: Aplica formatação do Prettier
STYLE: Remove espaços em branco
STYLE: Organiza imports alfabeticamente
```

### 🧪 TEST

**Use quando:** Trabalhar com testes

```bash
TEST: Adiciona testes para serviço de email
TEST: Corrige teste quebrado do componente
TEST: Aumenta cobertura do módulo de pagamento
```

### 🔧 CHORE

**Use quando:** Fazer tarefas de manutenção

```bash
CHORE: Atualiza dependências do projeto
CHORE: Configura pre-commit hooks
CHORE: Remove arquivos temporários
```

### ⚡ OPTIMIZE

**Use quando:** Melhorar performance

```bash
OPTIMIZE: Implementa cache em consultas pesadas
OPTIMIZE: Reduz tamanho do bundle em 40%
OPTIMIZE: Melhora tempo de carregamento inicial
```

### ⚙️ CONFIG

**Use quando:** Alterar configurações

```bash
CONFIG: Adiciona variáveis de ambiente para produção
CONFIG: Atualiza configuração do ESLint
CONFIG: Configura Docker para desenvolvimento
```

### 🚀 RELEASE

**Use quando:** Preparar nova versão

```bash
RELEASE: Prepara versão 1.2.0
RELEASE: Atualiza changelog para v2.0.0
RELEASE: Bump version para 3.0.0-beta
```

### 📦 DEPLOY

**Use quando:** Ajustar processo de deploy

```bash
DEPLOY: Adiciona script de deploy automático
DEPLOY: Configura CI/CD no GitHub Actions
DEPLOY: Ajusta configurações do Nginx
```

### 🔒 SECURITY

**Use quando:** Tratar questões de segurança

```bash
SECURITY: Corrige vulnerabilidade XSS
SECURITY: Atualiza dependências vulneráveis
SECURITY: Implementa rate limiting
```

## ⚡ Quick Tips

### ✅ Boas Práticas

1. **Use tempo imperativo:** "Adiciona" ao invés de "Adicionando" ou "Adicionado"
2. **Seja específico:** "Corrige validação de CPF" ao invés de "Corrige bug"
3. **Limite a linha:** Máximo 50 caracteres no título
4. **Capitalize:** Sempre comece com letra maiúscula após o prefixo
5. **Sem ponto final:** Não use ponto no final do título

### ❌ Evite

```bash
# Ruim
fix: correção                              # Muito vago
FEATURE: Adicionando nova funcionalidade.  # Gerúndio e ponto final
Docs: update                               # Prefixo incorreto e sem descrição

# Bom
FIX: Corrige validação de email em formulário de cadastro
FEATURE: Adiciona exportação de relatórios em PDF
DOCS: Atualiza exemplos de uso da API de pagamentos
```

## 🔄 Prefixos Combinados

Em casos raros, você pode precisar combinar ações:

```bash
FEATURE/DOCS: Adiciona endpoint de busca com documentação
FIX/TEST: Corrige bug e adiciona teste de regressão
REFACTOR/OPTIMIZE: Reestrutura queries para melhor performance
```

**⚠️ Use com moderação!** Prefira commits separados quando possível.

## 📊 Impacto no Versionamento Semântico

| Prefixo | Major | Minor | Patch |
|---------|-------|-------|-------|
| FIX | - | - | ✅ |
| FEATURE | - | ✅ | - |
| REFACTOR | - | - | ✅ |
| DOCS | - | - | - |
| STYLE | - | - | - |
| TEST | - | - | - |
| CHORE | - | - | - |
| OPTIMIZE | - | - | ✅ |
| CONFIG | - | - | - |
| RELEASE | ✅ | ✅ | ✅ |
| DEPLOY | - | - | - |
| SECURITY | - | - | ✅ |

**Breaking Changes:** Adicione `BREAKING CHANGE:` no corpo do commit para indicar mudanças que quebram compatibilidade (major version).

---

[← Voltar ao README](README.md) | [Próximo: Workflow por Fases →](02-WORKFLOW-FASES.md)

---
