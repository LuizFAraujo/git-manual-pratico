<!-- markdownlint-disable MD024 -->

# 💡 Exemplos Práticos de Commits

[← Voltar ao README](../README.md)

## 📝 Exemplos por Prefixo

### 🐛 FIX - Correções

#### Simples

```bash
FIX: Corrige erro de digitação no botão de enviar
FIX: Remove duplicação de itens no carrinho
FIX: Corrige link quebrado no menu
```

#### Detalhado

```bash
FIX: Corrige erro de autenticação em sessões expiradas

- Token não estava sendo renovado automaticamente
- Adiciona interceptor para refresh token
- Redireciona para login apenas em erro 401 final
```

#### Com referência

```bash
FIX(#234): Resolve problema de layout em dispositivos móveis

O menu hambúrguer não estava aparecendo em telas < 768px
devido a um conflito de z-index com o header.

Closes #234
```

### ✨ FEATURE - Funcionalidades

#### Simples

```bash
FEATURE: Adiciona botão de compartilhar
FEATURE: Implementa modo escuro
FEATURE: Cria página de perfil do usuário
```

#### Detalhado

```bash
FEATURE: Implementa sistema de notificações push

- Configuração do service worker
- Interface de permissões do usuário  
- Fila de notificações offline
- Integração com Firebase Cloud Messaging
- Suporte para Chrome, Firefox e Safari
```

#### Com breaking change

```bash
FEATURE: Migra autenticação para OAuth 2.0

BREAKING CHANGE: A API de login antiga foi removida.
Todos os clients devem atualizar para usar o novo
endpoint /api/v2/auth/oauth
```

### ♻️ REFACTOR - Refatoração

#### Simples

```bash
REFACTOR: Extrai constantes mágicas para config
REFACTOR: Simplifica lógica de validação
REFACTOR: Move helpers para pasta utils
```

#### Detalhado

```bash
REFACTOR: Reestrutura componentes para Composition Pattern

- Separa lógica de apresentação
- Cria componentes menores e reutilizáveis
- Remove prop drilling usando Context API
- Melhora testabilidade dos componentes
```

### 📚 DOCS - Documentação

#### Simples

```bash
DOCS: Atualiza instruções de instalação
DOCS: Corrige exemplos da API
DOCS: Adiciona seção de FAQ
```

#### Detalhado

```bash
DOCS: Adiciona documentação completa da API REST

- Endpoints disponíveis com exemplos
- Códigos de erro e suas descrições
- Rate limiting e autenticação
- Exemplos em cURL, JavaScript e Python
```

### 🎨 STYLE - Formatação

#### Simples

```bash
STYLE: Remove espaços em branco
STYLE: Organiza imports alfabeticamente
STYLE: Aplica formatação do Prettier
```

#### Detalhado

```bash
STYLE: Padroniza código segundo style guide

- Aplica regras do ESLint
- Corrige indentação para 2 espaços
- Remove console.logs esquecidos
- Adiciona ponto e vírgula faltante
```

### 🧪 TEST - Testes

#### Simples

```bash
TEST: Adiciona teste para função de desconto
TEST: Corrige teste quebrado do header
TEST: Aumenta cobertura do módulo auth
```

#### Detalhado

```bash
TEST: Implementa suite completa para carrinho de compras

- Testes unitários para cálculos
- Testes de integração com API
- Mocks para serviços externos
- Cobertura aumentada de 45% para 87%
```

### 🔧 CHORE - Tarefas

#### Simples

```bash
CHORE: Atualiza dependências
CHORE: Remove código comentado
CHORE: Adiciona script de build
```

#### Detalhado

```bash
CHORE: Atualiza todas as dependências major

- React 17 → 18
- TypeScript 4.9 → 5.3
- Webpack 4 → 5
- Remove packages deprecated
```

### ⚡ OPTIMIZE - Otimização

#### Simples

```bash
OPTIMIZE: Reduz tamanho das imagens
OPTIMIZE: Implementa lazy loading
OPTIMIZE: Cache de consultas frequentes
```

#### Detalhado

```bash
OPTIMIZE: Melhora performance do carregamento inicial

- Code splitting por rotas
- Lazy loading de componentes pesados
- Otimização de imagens com WebP
- Bundle reduzido de 2.4MB para 890KB
- First Paint melhorado em 65%
```

### ⚙️ CONFIG - Configuração

#### Simples

```bash
CONFIG: Adiciona variáveis de ambiente
CONFIG: Atualiza porta do servidor
CONFIG: Configura CORS
```

#### Detalhado

```bash
CONFIG: Configura ambiente de desenvolvimento Docker

- Dockerfile para desenvolvimento
- docker-compose com hot reload
- Volumes para persistência de dados
- Network para comunicação entre containers
```

### 🚀 RELEASE - Lançamento

#### Patch

```bash
RELEASE: v1.0.1 - Correções de bugs

- Corrige erro de login
- Resolve problema de cache
- Ajusta tradução PT-BR
```

#### Minor

```bash
RELEASE: v1.1.0 - Novas funcionalidades

- Sistema de notificações
- Exportação em PDF
- Tema escuro
- Melhorias de performance
```

#### Major

```bash
RELEASE: v2.0.0 - Nova versão major

BREAKING CHANGES:
- Nova estrutura de API
- Mudança no schema do banco
- Remoção de endpoints deprecated

Features:
- Dashboard completamente redesenhado
- Sistema de plugins
- Multi-tenancy
```

### 📦 DEPLOY - Implantação

#### Simples

```bash
DEPLOY: Adiciona health check endpoint
DEPLOY: Configura SSL
DEPLOY: Atualiza nginx.conf
```

#### Detalhado

```bash
DEPLOY: Configura CI/CD com GitHub Actions

- Build automático em pull requests
- Testes obrigatórios antes do merge
- Deploy automático para staging
- Deploy manual para produção com aprovação
```

### 🔒 SECURITY - Segurança

#### Simples

```bash
SECURITY: Remove logs sensíveis
SECURITY: Atualiza biblioteca vulnerável
SECURITY: Adiciona validação de input
```

#### Detalhado

```bash
SECURITY: Implementa proteção completa contra XSS

- Sanitização de todos os inputs do usuário
- Content Security Policy configurado
- Escape de dados em templates
- Validação no frontend e backend
```

## 📋 Templates Prontos para Copiar

### Template Básico

```bash
PREFIXO: Descrição clara do que foi feito
```

### Template com Corpo

```bash
PREFIXO: Resumo da mudança (máx 50 caracteres)

Explicação mais detalhada do que foi feito e por quê.
Pode ter múltiplas linhas e incluir:

- Lista de mudanças
- Motivação da mudança
- Impactos conhecidos
```

### Template com Issue

```bash
PREFIXO(#123): Resumo da mudança

Descrição detalhada da solução implementada.

Fixes #123
```

### Template com Co-authors

```bash
PREFIXO: Implementação realizada em pair programming

Descrição da mudança.

Co-authored-by: Nome <email@example.com>
Co-authored-by: Outro <outro@example.com>
```

### Template Breaking Change

```bash
PREFIXO: Mudança significativa no sistema

BREAKING CHANGE: Descrição do que quebra e como migrar.

A API antiga /v1/users foi removida.
Use /v2/users com o novo formato de resposta.
```

## 🎯 Commits Multi-linha Complexos

### Exemplo 1 - Feature Completa

```bash
FEATURE: Sistema completo de autenticação multi-factor

Implementações:
- Login com email/senha
- Autenticação com Google e GitHub  
- Two-factor authentication (2FA)
- Recovery codes para backup
- Remember me com refresh tokens

Segurança:
- Tokens JWT com expiração configurável
- Rate limiting por IP
- Captcha após 3 tentativas falhas
- Hash bcrypt para senhas

UI/UX:
- Telas responsivas
- Feedback visual em tempo real
- Loading states apropriados
- Mensagens de erro claras

Testes:
- Unitários: 95% cobertura
- E2E: fluxos principais
- Segurança: penetration tests básicos

Documentação:
- API endpoints documentados
- Guia de integração
- Exemplos de uso

Performance:
- Login < 200ms
- Cache de sessões Redis
- Lazy loading de providers

Refs: #123, #124, #125
```

### Exemplo 2 - Refactor Importante

```bash
REFACTOR: Migração completa para arquitetura hexagonal

Motivação:
O código estava com alto acoplamento e difícil de testar.
A nova arquitetura separa claramente as camadas.

Mudanças estruturais:
- Domain: entidades e regras de negócio puras
- Application: casos de uso e serviços
- Infrastructure: adapters e framework específicos
- Presentation: controllers e views

Benefícios alcançados:
- Testabilidade: agora é possível testar sem mocks complexos
- Manutenibilidade: cada camada tem responsabilidade clara
- Flexibilidade: fácil trocar banco ou framework

Impactos:
- Todos os imports foram atualizados
- Estrutura de pastas completamente nova
- Necessário atualizar docs de onboarding

Migration guide disponível em /docs/migration-v2.md
```

## ⚠️ Exemplos do que NÃO fazer

### ❌ Ruins

```bash
fix: correção                 # Muito vago
UPDATE: código                # Prefixo não existe
Test: Adicionando testes.     # Capitalização errada e ponto final
fazendo mudanças              # Sem prefixo
FEATURE: Implementando...     # Gerúndio
FIX: fix bug                  # Redundante
```

### ✅ Correções

```bash
FIX: Corrige validação de CPF no formulário
CHORE: Atualiza configuração do ESLint
TEST: Adiciona testes para módulo de pagamento
REFACTOR: Extrai lógica de cálculo para utils
FEATURE: Implementa busca por categorias
FIX: Resolve erro de timeout em requisições lentas
```

## 💡 Dicas Finais

1. **Commits atômicos**: Uma mudança lógica por commit
2. **Presente do imperativo**: "Adiciona" não "Adicionando"
3. **Sem ponto final**: No título do commit
4. **Seja específico**: Diga o que e onde mudou
5. **Contexto quando necessário**: Use o corpo para explicar o porquê

---

[← Anterior: Workflow por Fases](02-WORKFLOW-FASES.md) | [Próximo: Estrutura das Mensagens →](04-ESTRUTURA-MENSAGEM.md)

---
