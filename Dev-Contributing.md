# 🤝 Como Contribuir

<div align="center">

**Guia para contribuir com o TSiJUKEBOX Enterprise**

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](https://github.com/B0yZ4kr14/TSiJUKEBOX/pulls)
[![Contributors](https://img.shields.io/badge/contributors-welcome-blue?style=for-the-badge)](https://github.com/B0yZ4kr14/TSiJUKEBOX/graphs/contributors)

</div>

---

## 🎯 Visão Geral

O TSiJUKEBOX é um projeto de código aberto dedicado ao domínio público. Contribuições de todos os tipos são bem-vindas, desde correções de bugs até novos recursos.

---

## 🚀 Primeiros Passos

### 1. Fork o Repositório

Clique no botão **Fork** no GitHub para criar sua cópia do repositório.

### 2. Clone seu Fork

```bash
git clone https://github.com/SEU_USUARIO/TSiJUKEBOX.git
cd TSiJUKEBOX
```

### 3. Configure o Upstream

```bash
git remote add upstream https://github.com/B0yZ4kr14/TSiJUKEBOX.git
```

### 4. Instale Dependências

```bash
pnpm install
```

### 5. Crie uma Branch

```bash
git checkout -b feature/minha-feature
```

---

## 📝 Tipos de Contribuição

| Tipo | Descrição | Label |
|------|-----------|-------|
| 🐛 **Bug Fix** | Correção de bugs | `bug` |
| ✨ **Feature** | Novo recurso | `enhancement` |
| 📚 **Docs** | Documentação | `documentation` |
| 🎨 **Style** | Estilo/UI | `style` |
| ♻️ **Refactor** | Refatoração | `refactor` |
| 🧪 **Test** | Testes | `test` |
| 🔧 **Config** | Configuração | `config` |

---

## 💻 Padrões de Código

### TypeScript

O projeto utiliza TypeScript com configuração estrita. Siga as convenções:

| Convenção | Exemplo |
|-----------|---------|
| **Componentes** | PascalCase (`PlayerControls.tsx`) |
| **Hooks** | camelCase com prefixo `use` (`usePlayer.ts`) |
| **Utilitários** | camelCase (`formatTime.ts`) |
| **Constantes** | SCREAMING_SNAKE_CASE (`MAX_VOLUME`) |
| **Interfaces** | PascalCase com prefixo `I` (`IPlayerState`) |
| **Types** | PascalCase (`PlayerState`) |

### Commits

Utilize [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

| Type | Descrição |
|------|-----------|
| `feat` | Novo recurso |
| `fix` | Correção de bug |
| `docs` | Documentação |
| `style` | Formatação |
| `refactor` | Refatoração |
| `test` | Testes |
| `chore` | Manutenção |

**Exemplos:**

```bash
feat(player): add shuffle mode
fix(spotify): resolve authentication timeout
docs(readme): update installation instructions
```

---

## 🔄 Workflow de Pull Request

### 1. Sincronize com Upstream

```bash
git fetch upstream
git rebase upstream/main
```

### 2. Execute Testes

```bash
pnpm test
pnpm lint
pnpm typecheck
```

### 3. Commit suas Mudanças

```bash
git add .
git commit -m "feat(player): add new feature"
```

### 4. Push para seu Fork

```bash
git push origin feature/minha-feature
```

### 5. Abra um Pull Request

Vá ao GitHub e abra um PR para `main`.

---

## 🧪 Testes

### Executar Testes

```bash
# Todos os testes
pnpm test

# Testes unitários
pnpm test:unit

# Testes E2E
pnpm test:e2e

# Coverage
pnpm test:coverage
```

### Escrever Testes

Utilize Vitest para testes unitários e Playwright para E2E:

```typescript
// src/hooks/__tests__/usePlayer.test.ts
import { renderHook } from '@testing-library/react';
import { usePlayer } from '../usePlayer';

describe('usePlayer', () => {
  it('should initialize with default state', () => {
    const { result } = renderHook(() => usePlayer());
    expect(result.current.isPlaying).toBe(false);
  });
});
```

---

## 📋 Checklist de PR

Antes de submeter seu PR, verifique:

| Item | Descrição |
|------|-----------|
| ✅ | Código segue os padrões do projeto |
| ✅ | Testes passam (`pnpm test`) |
| ✅ | Lint passa (`pnpm lint`) |
| ✅ | TypeScript compila (`pnpm typecheck`) |
| ✅ | Documentação atualizada (se necessário) |
| ✅ | Commits seguem Conventional Commits |
| ✅ | PR tem descrição clara |

---

## 🐛 Reportando Bugs

Ao reportar um bug, inclua:

| Informação | Descrição |
|------------|-----------|
| **Descrição** | O que aconteceu vs. o esperado |
| **Passos** | Como reproduzir o bug |
| **Ambiente** | OS, browser, versão do Node |
| **Logs** | Console logs, stack traces |
| **Screenshots** | Se aplicável |

---

## 💡 Sugerindo Features

Para sugerir uma feature:

1. Verifique se já não existe uma issue similar
2. Abra uma issue com o template de feature request
3. Descreva o problema que a feature resolve
4. Proponha uma solução (opcional)

---

## 📚 Recursos

| Recurso | Link |
|---------|------|
| **Documentação** | [docs/README.md](https://github.com/B0yZ4kr14/TSiJUKEBOX/blob/main/docs/README.md) |
| **Arquitetura** | [Dev-Architecture](Dev-Architecture) |
| **API Reference** | [Dev-API-Reference](Dev-API-Reference) |
| **Testes** | [Dev-Testing](Dev-Testing) |

---

## ⚔️ Licença

Ao contribuir, você concorda que suas contribuições serão dedicadas ao domínio público, assim como o projeto principal.

---

<div align="center">

**Desenvolvido por [B0.y_Z4kr14](https://github.com/B0yZ4kr14)** • *TSI Telecom*

</div>
