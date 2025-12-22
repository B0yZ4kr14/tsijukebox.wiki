# 🏗️ Arquitetura do Sistema

<div align="center">

**Visão geral da arquitetura do TSiJUKEBOX Enterprise**

[![React](https://img.shields.io/badge/React-18.3-61dafb?style=for-the-badge&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178c6?style=for-the-badge&logo=typescript)](https://typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ecf8e?style=for-the-badge&logo=supabase)](https://supabase.com)

</div>

---

## 📐 Visão Geral

O TSiJUKEBOX é construído com uma arquitetura moderna baseada em React e TypeScript, utilizando Supabase como backend-as-a-service. O sistema foi projetado para ser escalável, manutenível e de alta performance.

---

## 🏛️ Camadas da Arquitetura

### Frontend (React + TypeScript)

| Camada | Responsabilidade | Tecnologias |
|--------|------------------|-------------|
| **UI Components** | Renderização visual | React, shadcn/ui, Tailwind CSS |
| **State Management** | Gerenciamento de estado | Zustand, React Query |
| **Routing** | Navegação | React Router v6 |
| **Forms** | Formulários e validação | React Hook Form, Zod |

### Backend (Supabase)

| Serviço | Função | Tecnologia |
|---------|--------|------------|
| **Auth** | Autenticação e autorização | Supabase Auth |
| **Database** | Armazenamento de dados | PostgreSQL |
| **Storage** | Arquivos e mídia | Supabase Storage |
| **Edge Functions** | Lógica serverless | Deno |
| **Realtime** | Atualizações em tempo real | WebSockets |

---

## 📁 Estrutura de Diretórios

```
src/
├── components/          # Componentes React
│   ├── auth/           # Autenticação
│   ├── player/         # Player de música
│   ├── settings/       # Configurações
│   ├── spotify/        # Integração Spotify
│   ├── ui/             # Primitivos UI (shadcn)
│   └── youtube/        # YouTube Music
├── contexts/           # React Contexts
├── hooks/              # Custom Hooks
│   ├── auth/           # Hooks de autenticação
│   ├── player/         # Hooks do player
│   ├── spotify/        # Hooks do Spotify
│   └── youtube/        # Hooks do YouTube
├── lib/                # Utilitários
├── pages/              # Páginas de rotas
├── stores/             # Zustand stores
├── types/              # TypeScript types
└── i18n/               # Traduções
```

---

## 🔄 Fluxo de Dados

O sistema utiliza um padrão unidirecional de fluxo de dados:

| Etapa | Descrição |
|-------|-----------|
| **1. User Action** | Usuário interage com a UI |
| **2. Hook/Store** | Ação é processada por hook ou store |
| **3. API Call** | Requisição para Supabase (se necessário) |
| **4. State Update** | Estado é atualizado |
| **5. Re-render** | Componentes são re-renderizados |

---

## 🎣 Hooks Architecture

O sistema possui mais de 52 custom hooks organizados por domínio:

| Categoria | Hooks | Exemplos |
|-----------|-------|----------|
| **Auth** | 8 | `useAuth`, `useSession`, `usePermissions` |
| **Player** | 12 | `usePlayer`, `useQueue`, `usePlayback` |
| **Spotify** | 10 | `useSpotify`, `useSpotifyAuth`, `useSpotifyPlayer` |
| **YouTube** | 8 | `useYouTube`, `useYouTubeSearch` |
| **Settings** | 6 | `useSettings`, `useTheme`, `useLanguage` |
| **System** | 8 | `useSystemMonitor`, `useNetwork` |

---

## 🧩 Componentes

O sistema possui mais de 95 componentes organizados:

| Categoria | Quantidade | Descrição |
|-----------|------------|-----------|
| **UI Primitives** | 40+ | Botões, inputs, modais (shadcn/ui) |
| **Player** | 15 | Controles de reprodução |
| **Auth** | 8 | Login, registro, perfil |
| **Settings** | 12 | Painéis de configuração |
| **Spotify** | 10 | Componentes específicos do Spotify |
| **YouTube** | 10 | Componentes do YouTube Music |

---

## 🔐 Segurança

| Recurso | Implementação |
|---------|---------------|
| **Autenticação** | Supabase Auth com JWT |
| **Autorização** | RBAC (Admin, User, Newbie) |
| **API Security** | Row Level Security (RLS) |
| **HTTPS** | Nginx com SSL/TLS |
| **CORS** | Configuração restritiva |

---

## 📊 Monitoramento

| Ferramenta | Função |
|------------|--------|
| **Grafana** | Dashboards e visualização |
| **Prometheus** | Coleta de métricas |
| **Systemd** | Gerenciamento de serviços |

---

## 📚 Documentação Relacionada

| Documento | Descrição |
|-----------|-----------|
| [📖 API Reference](Dev-API-Reference) | Documentação completa de hooks e contexts |
| [🛣️ Sistema de Rotas](Dev-Routes) | Documentação de rotas |
| [🤝 Como Contribuir](Dev-Contributing) | Guia de contribuição |
| [🧪 Guia de Testes](Dev-Testing) | Guia de testes |

---

<div align="center">

**Desenvolvido por [B0.y_Z4kr14](https://github.com/B0yZ4kr14)** • *TSI Telecom*

</div>
