<!-- markdownlint-disable MD024 -->

# 📝 Estrutura das Mensagens de Commit

[← Voltar ao README](../README.md)

## 🎯 Anatomia de uma Mensagem de Commit

Uma mensagem de commit bem estruturada possui três partes:

```bash
<título>
                    ← linha em branco
<corpo>
                    ← linha em branco  
<rodapé>
```

## 📏 Regras do Título

### Formato

```bash
PREFIXO: Descrição concisa da mudança
```

### Regras

1. **Máximo 50 caracteres** (ideal), 72 (limite)
2. **Começar com prefixo** em MAIÚSCULAS
3. **Dois pontos e espaço** após o prefixo
4. **Primeira letra maiúscula** após o prefixo
5. **Sem ponto final**
6. **Tempo presente do imperativo**

### ✅ Exemplos Corretos

```bash
FIX: Corrige erro de validação no formulário
FEATURE: Adiciona exportação de relatórios
DOCS: Atualiza instruções de instalação
```

### ❌ Exemplos Incorretos

```bash
fix: corrige erro de validação no formulário   # Prefixo minúsculo
FIX: Corrigindo erro de validação.             # Gerúndio e ponto final
FIX Corrige erro                               # Falta dois pontos
FIX: corrige erro de validação no formulário   # Letra minúscula
```

## 📄 Regras do Corpo (Opcional)

Use o corpo quando precisar explicar **o quê** e **por quê**, não o **como**.

### Formato

- Separado do título por **uma linha em branco**
- **Quebrar linhas em 72 caracteres**
- Pode ter **múltiplos parágrafos**
- Pode incluir **listas com bullets**

### Exemplo

```bash
REFACTOR: Reestrutura módulo de autenticação

A estrutura anterior estava causando dependências circulares
e dificultando os testes unitários. Esta refatoração:

- Separa a lógica de negócio da camada de apresentação
- Remove dependências circulares entre módulos
- Facilita a criação de mocks para testes
- Melhora a legibilidade e manutenibilidade

Isso não altera nenhuma funcionalidade existente, apenas
reorganiza o código para melhor arquitetura.
```

## 🔗 Regras do Rodapé (Opcional)

Use para referências e metadados.

### Tipos Comuns

#### Referências de Issues

```bash
Fixes #123
Closes #456
Related to #789
Refs #321
```

#### Breaking Changes

```bash
BREAKING CHANGE: Descrição do que quebra
```

#### Co-autoria

```bash
Co-authored-by: Nome <email@example.com>
```

#### Revisado por

```bash
Reviewed-by: Nome <email@example.com>
```

#### Links externos

```bash
See: https://docs.example.com/migration
```

## 📋 Formatos Completos

### 1️⃣ Formato Simples (Mais Comum)

```bash
PREFIXO: Descrição curta e objetiva
```

**Exemplo:**

```bash
FIX: Corrige cálculo de desconto no checkout
```

### 2️⃣ Formato com Contexto

```bash
PREFIXO(escopo): Descrição curta

Contexto adicional sobre a mudança.
```

**Exemplo:**

```bash
FEATURE(auth): Adiciona login com biometria

Implementa autenticação usando FaceID no iOS e
impressão digital no Android.
```

### 3️⃣ Formato com Issue

```bash
PREFIXO(#numero): Descrição curta

Explicação detalhada.

Closes #numero
```

**Exemplo:**

```bash
FIX(#234): Resolve erro de timeout em uploads grandes

Aumenta o limite de timeout de 30s para 5min para
permitir upload de arquivos até 100MB.

Closes #234
```

### 4️⃣ Formato Completo

```bash
PREFIXO(escopo): Descrição curta

Corpo explicando o contexto, motivação e impactos
da mudança. Pode ter múltiplos parágrafos.

Lista de mudanças:
- Primeira mudança
- Segunda mudança
- Terceira mudança

BREAKING CHANGE: Descrição do que quebra.

Fixes #123
Co-authored-by: João <joao@example.com>
```

## 🎨 Escopos Comuns

Escopos ajudam a identificar a área afetada:

```bash
FEATURE(api): Adiciona endpoint de busca
FIX(ui): Corrige alinhamento do menu
TEST(auth): Adiciona testes de integração
DOCS(readme): Atualiza instruções de deploy
STYLE(button): Ajusta padding dos botões
CONFIG(webpack): Otimiza build de produção
```

### Escopos Típicos

- `api` - Backend/API
- `ui` - Interface/Frontend
- `db` - Banco de dados
- `auth` - Autenticação
- `deps` - Dependências
- `config` - Configurações
- `build` - Build/Compilação
- `ci` - Integração contínua
- `test` - Testes
- `docs` - Documentação

## 🌟 Boas Práticas

### ✅ FAÇA

1. **Seja específico**

   ```bash
   FIX: Corrige validação de CPF em formulário de cadastro
   # Ao invés de: FIX: Corrige bug
   ```

2. **Use imperativo presente**

   ```bash
   FEATURE: Adiciona filtro por categoria
   # Ao invés de: FEATURE: Adicionado filtro por categoria
   ```

3. **Explique o porquê no corpo**

   ```bash
   REFACTOR: Separa lógica de validação
   
   A validação estava misturada com a lógica de apresentação,
   dificultando testes e reuso em outros componentes.
   ```

4. **Mantenha consistência**
   - Sempre use o mesmo idioma
   - Mantenha o mesmo estilo
   - Siga as convenções da equipe

### ❌ NÃO FAÇA

1. **Commits vagos**

   ```bash
   FIX: Correções     # O que foi corrigido?
   CHORE: Ajustes     # Que tipo de ajustes?
   UPDATE: Mudanças   # UPDATE não é um prefixo válido
   ```

2. **Misturar mudanças**

   ```bash
   FIX: Corrige bug e adiciona feature e atualiza docs
   # Deveria ser 3 commits separados
   ```

3. **Usar caracteres especiais desnecessários**

   ```bash
   FIX: 🐛 Corrige bug!!!!! 💯    # Evite emojis e exclamações
   ```

4. **Incluir informações sensíveis**

   ```bash
   CONFIG: Adiciona senha=123456 no .env    # NUNCA!
   ```

## 📊 Exemplos Comparativos

### ❌ Ruim → ✅ Bom

```bash
❌ fix
✅ FIX: Corrige loop infinito na busca de produtos

❌ Mudanças no código
✅ REFACTOR: Extrai lógica de validação para helpers

❌ FEATURE: Adicionando nova funcionalidade...
✅ FEATURE: Adiciona sistema de cupons de desconto

❌ arruma botão
✅ STYLE: Ajusta alinhamento do botão de enviar

❌ FIX: Corrige bug #123
✅ FIX(#123): Corrige erro de autenticação em tokens expirados
```

## 🔄 Commits com Múltiplas Mudanças

Se você precisa fazer múltiplas mudanças relacionadas:

### Opção 1: Commits Separados (Preferível)

```bash
git add src/auth.js
git commit -m "REFACTOR: Extrai funções de validação"

git add tests/auth.test.js  
git commit -m "TEST: Adiciona testes para validação"

git add docs/auth.md
git commit -m "DOCS: Atualiza documentação de auth"
```

### Opção 2: Commit Único Detalhado

```bash
REFACTOR: Reestrutura módulo de autenticação completo

- Extrai funções de validação para utils/
- Adiciona testes unitários com 90% cobertura
- Atualiza documentação com novos exemplos
- Remove código duplicado entre login e registro

Todas as mudanças são relacionadas à reestruturação
do módulo de autenticação para melhor manutenibilidade.
```

## 💬 Usando Aspas em Mensagens

### Com aspas simples

```bash
git commit -m 'FIX: Corrige erro quando valor é "undefined"'
```

### Com aspas duplas (escapadas)

```bash
git commit -m "FIX: Corrige erro quando valor é \"undefined\""
```

### Para mensagens complexas, use editor

```bash
git commit  # Abre editor configurado
```

## 📝 Template para Times

Crie um `.gitmessage` template:

```bash
PREFIXO: 

# Por que essa mudança é necessária?


# Que problema ela resolve?


# Há algum efeito colateral?


# Referências:
# Fixes #
# Related to #
```

Configure:

```bash
git config --global commit.template ~/.gitmessage
```

## 🎯 Checklist Final

Antes de fazer commit, verifique:

- [ ] O prefixo está correto?
- [ ] A descrição é clara e específica?
- [ ] Está no imperativo presente?
- [ ] Tem menos de 50 caracteres no título?
- [ ] Explica o porquê (se necessário)?
- [ ] Referencia issues relacionadas?
- [ ] Não contém informações sensíveis?
- [ ] É uma mudança atômica?

---

[← Anterior: Exemplos de Commits](03-EXEMPLOS-COMMITS.md) | [Próximo: Comandos Essenciais →](05-COMANDOS-ESSENCIAIS.md)

---
