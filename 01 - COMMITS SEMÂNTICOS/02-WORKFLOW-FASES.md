<!-- markdownlint-disable MD024 -->

# 🔄 Workflow por Fases do Projeto

[← Voltar ao README](../README.md)

## 📊 Visão Geral do Workflow

O desenvolvimento de um projeto segue naturalmente estas fases, e cada fase tem seus prefixos mais comuns:

```bash
🧱 INÍCIO → ✍️ DESENVOLVIMENTO → 🧪 VALIDAÇÃO → 🧹 REFINAMENTO → 🚀 ENTREGA
```

## 🧱 Fase 1: INÍCIO

**Objetivo:** Configurar ambiente e estrutura base do projeto

### Prefixos Comuns

- `CHORE` - Setup inicial, estrutura de pastas
- `CONFIG` - Configurações de ferramentas e ambiente

### Exemplos de Commits

```bash
CHORE: Inicializa projeto com create-react-app
CHORE: Cria estrutura de pastas do projeto
CONFIG: Configura ESLint e Prettier
CONFIG: Adiciona arquivo de variáveis de ambiente
CHORE: Instala dependências iniciais
CONFIG: Configura Docker para desenvolvimento
```

### Checklist da Fase

- [ ] Repositório Git iniciado
- [ ] Estrutura de pastas definida
- [ ] Dependências básicas instaladas
- [ ] Linters e formatadores configurados
- [ ] README inicial criado
- [ ] .gitignore configurado

## ✍️ Fase 2: DESENVOLVIMENTO

**Objetivo:** Implementar funcionalidades principais

### Prefixos Comuns

- `FEATURE` - Novas funcionalidades
- `STYLE` - Ajustes visuais e formatação
- `DOCS` - Documentação do código

### Exemplos de Commits

```bash
FEATURE: Implementa tela de login
FEATURE: Cria componente de header responsivo
STYLE: Aplica tema dark mode
FEATURE: Adiciona validação de formulários
DOCS: Documenta funções do módulo de autenticação
FEATURE: Integra API de pagamentos
STYLE: Ajusta espaçamento dos componentes
```

### Checklist da Fase

- [ ] Features principais implementadas
- [ ] Interface de usuário criada
- [ ] Integração com APIs
- [ ] Validações implementadas
- [ ] Código documentado
- [ ] Estilo visual aplicado

## 🧪 Fase 3: VALIDAÇÃO

**Objetivo:** Testar e corrigir problemas

### Prefixos Comuns

- `TEST` - Criação de testes
- `FIX` - Correção de bugs encontrados

### Exemplos de Commits

```bash
TEST: Adiciona testes unitários para serviço de usuário
FIX: Corrige erro de validação em campos vazios
TEST: Implementa testes de integração da API
FIX: Resolve problema de sessão expirada
TEST: Adiciona testes E2E para fluxo de compra
FIX: Corrige cálculo incorreto de frete
TEST: Aumenta cobertura de testes para 80%
```

### Checklist da Fase

- [ ] Testes unitários escritos
- [ ] Testes de integração implementados
- [ ] Bugs críticos corrigidos
- [ ] Cobertura de testes adequada
- [ ] Testes E2E para fluxos principais
- [ ] Validação em diferentes navegadores

## 🧹 Fase 4: REFINAMENTO

**Objetivo:** Otimizar e melhorar código

### Prefixos Comuns

- `REFACTOR` - Melhorias internas
- `OPTIMIZE` - Performance

### Exemplos de Commits

```bash
REFACTOR: Extrai lógica duplicada para helpers
OPTIMIZE: Implementa lazy loading de imagens
REFACTOR: Simplifica estrutura de componentes
OPTIMIZE: Reduz tamanho do bundle principal
REFACTOR: Reorganiza arquitetura para clean code
OPTIMIZE: Adiciona cache em requisições frequentes
REFACTOR: Remove código morto e comentários antigos
```

### Checklist da Fase

- [ ] Código refatorado e limpo
- [ ] Performance otimizada
- [ ] Bundle size reduzido
- [ ] Queries otimizadas
- [ ] Código morto removido
- [ ] Padrões de código aplicados

## 🚀 Fase 5: ENTREGA

**Objetivo:** Preparar para produção

### Prefixos Comuns

- `SECURITY` - Segurança
- `RELEASE` - Versionamento
- `DEPLOY` - Configuração de produção

### Exemplos de Commits

```bash
SECURITY: Implementa proteção contra XSS
RELEASE: Prepara versão 1.0.0
DEPLOY: Configura pipeline CI/CD
SECURITY: Adiciona rate limiting nas APIs
RELEASE: Atualiza changelog para release
DEPLOY: Otimiza configurações do servidor
SECURITY: Remove logs sensíveis de produção
```

### Checklist da Fase

- [ ] Vulnerabilidades corrigidas
- [ ] Versão tagueada
- [ ] Changelog atualizado
- [ ] Build de produção otimizado
- [ ] Deploy automatizado configurado
- [ ] Monitoramento ativo

## 📈 Fluxo Completo - Exemplo Prático

### 🏗️ Projeto: Sistema de E-commerce

```bash
# 🧱 INÍCIO
CHORE: Inicializa projeto com Next.js
CONFIG: Configura TypeScript e paths aliases
CHORE: Adiciona bibliotecas de UI (Tailwind, shadcn)
CONFIG: Configura banco de dados PostgreSQL

# ✍️ DESENVOLVIMENTO
FEATURE: Cria página inicial com listagem de produtos
FEATURE: Implementa carrinho de compras
STYLE: Aplica design system da marca
FEATURE: Adiciona sistema de busca e filtros
DOCS: Documenta componentes principais
FEATURE: Implementa checkout em múltiplos passos

# 🧪 VALIDAÇÃO
TEST: Adiciona testes para componentes de produto
FIX: Corrige erro ao adicionar item duplicado
TEST: Implementa testes de integração do carrinho
FIX: Resolve problema de cálculo de desconto
TEST: Adiciona testes E2E para fluxo completo

# 🧹 REFINAMENTO
REFACTOR: Separa lógica de negócio da UI
OPTIMIZE: Implementa paginação virtual em listas
REFACTOR: Cria hooks customizados reutilizáveis
OPTIMIZE: Adiciona cache com React Query

# 🚀 ENTREGA
SECURITY: Implementa validação de dados no backend
RELEASE: Prepara versão 1.0.0 para produção
DEPLOY: Configura deploy automático na Vercel
SECURITY: Adiciona headers de segurança
```

## 🔄 Ciclo Contínuo

Após a entrega, o ciclo se repete para novas features:

```bash
ENTREGA → DESENVOLVIMENTO → VALIDAÇÃO → REFINAMENTO → ENTREGA
   ↑                                                      ↓
    ← -------------------------------------------------- ←
```

## 💡 Dicas por Fase

### 🏁 No Início

- Faça commits frequentes mesmo para pequenas configurações
- Documente decisões importantes no commit

### 🎨 No Desenvolvimento

- Um commit por feature pequena
- Agrupe mudanças relacionadas

### 🐛 Na Validação

- Sempre commite o teste antes da correção
- Referencie o bug/issue no commit

### ✨ No Refinamento

- Faça refactors pequenos e incrementais
- Teste após cada refatoração

### 🚢 Na Entrega

- Revise todos os commits antes do release
- Use tags para marcar versões

## 📊 Métricas por Fase

| Fase | Duração Típica | % do Projeto | Commits/Dia |
|------|----------------|--------------|-------------|
| 🧱 Início | 5-10% | 5% | 5-10 |
| ✍️ Desenvolvimento | 40-50% | 50% | 10-20 |
| 🧪 Validação | 15-20% | 20% | 15-25 |
| 🧹 Refinamento | 10-15% | 15% | 5-15 |
| 🚀 Entrega | 5-10% | 10% | 3-8 |

---

[← Anterior: Prefixos Semânticos](01-PREFIXOS-SEMANTICOS.md) | [Próximo: Exemplos de Commits →](03-EXEMPLOS-COMMITS.md)

---
