<div align="center">

# 🎵 TSiJUKEBOX Wiki

**Enterprise Music System v4.2.0** - Sistema kiosk musical profissional com integração Spotify, YouTube Music e arquivos locais.

[![Version](https://img.shields.io/badge/version-4.2.0-blue?style=for-the-badge)](https://github.com/B0yZ4kr14/TSiJUKEBOX/blob/main/docs/CHANGELOG.md)
[![License](https://img.shields.io/badge/license-Public%20Domain-green?style=for-the-badge)](https://github.com/B0yZ4kr14/TSiJUKEBOX/blob/main/LICENSE)
[![WCAG 2.1 AA](https://img.shields.io/badge/WCAG-2.1%20AA-success?style=for-the-badge)](https://github.com/B0yZ4kr14/TSiJUKEBOX/blob/main/docs/ACCESSIBILITY.md)
[![React](https://img.shields.io/badge/React-18.3-61dafb?style=for-the-badge&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178c6?style=for-the-badge&logo=typescript)](https://typescriptlang.org)

</div>

---

## ⚡ Instalação em Um Comando

```bash
curl -fsSL https://raw.githubusercontent.com/B0yZ4kr14/TSiJUKEBOX/main/scripts/install.py | sudo python3
```

**✅ Compatível com:** Arch Linux • CachyOS • Manjaro • EndeavourOS

📖 [Guia Completo de Instalação](Install-OneCommand)

---

## 📖 Navegação Rápida

### 🚀 Primeiros Passos
- [⚡ Instalação em Um Comando](Install-OneCommand)
- [🎯 Tutorial: Primeira Configuração](Tutorial-First-Setup)
- [📋 Requisitos do Sistema](https://github.com/B0yZ4kr14/TSiJUKEBOX/blob/main/docs/INSTALLATION.md#system-requirements)

### 🐧 CachyOS / Arch Linux
- [🐧 Instalação CachyOS](Install-CachyOS)
- [⚙️ Configuração de Shell](Shell-Configuration)
- [🖥️ Setup Openbox Kiosk](Openbox-Kiosk-Setup)
- [📦 Referência de Dependências](Dependencies-Reference)

### 🎧 Integrações de Música
- [🎵 Integração Spotify](Tutorial-Spotify-Integration)
- [📺 YouTube Music](Tutorial-YouTube-Music)
- [📁 Arquivos Locais](User-Guide-Local-Files)

### 🎤 Modos Especiais
- [🎤 Modo Karaoke](Tutorial-Karaoke-Mode)
- [🖥️ Modo Kiosk](Tutorial-Kiosk-Mode)

### 👤 Guias de Usuário
- [📖 Uso Básico](User-Guide-Basic)
- [🔧 Recursos Avançados](User-Guide-Advanced)
- [👨‍💼 Administração](User-Guide-Admin)

### ⚙️ Configuração
- [💾 Banco de Dados](Config-Database)
- [☁️ Backup na Nuvem](Config-Cloud-Backup)
- [🎨 Temas e Personalização](Config-Themes)
- [♿ Acessibilidade](Config-Accessibility)

### 👨‍💻 Desenvolvimento
- [🏗️ Arquitetura do Sistema](Dev-Architecture)
- [🛣️ Sistema de Rotas](Dev-Routes)
- [📖 Referência da API](Dev-API-Reference)
- [🤝 Como Contribuir](Dev-Contributing)
- [🧪 Guia de Testes](Dev-Testing)

---

## 🌟 Destaques do Sistema

### Multi-Provider Music

Integração com múltiplos provedores de música:

| Provider | Recursos | Status |
|----------|----------|--------|
| **Spotify** | Streaming via Spotify Connect, Playlists, Letras | ✅ |
| **YouTube Music** | Acesso a músicas e playlists | ✅ |
| **Arquivos Locais** | Suporte a MP3, FLAC, AAC, OGG, WAV | ✅ |

### Modos de Operação

| Modo | Comando | Descrição |
|------|---------|-----------|
| 🎵 **Completo** | `sudo python3 install.py` | Uso doméstico com tudo |
| 🖥️ **Kiosk** | `sudo python3 install.py --mode kiosk` | Bares, eventos, karaokês |
| 🖧 **Server** | `sudo python3 install.py --mode server` | Servidor headless |

### Recursos Enterprise

| Feature | Descrição | Status |
|---------|-----------|--------|
| 🔐 **RBAC** | Role-Based Access Control | ✅ |
| ☁️ **Cloud Backup** | Storj, Google Drive, AWS S3 | ✅ |
| 🌐 **i18n** | PT-BR, EN, ES | ✅ |
| ♿ **WCAG 2.1 AA** | Acessibilidade validada | ✅ |
| 📱 **PWA** | Progressive Web App | ✅ |

---

## 📋 Requisitos Mínimos

| Componente | Mínimo | Recomendado |
|------------|--------|-------------|
| **OS** | Linux, Windows, macOS | CachyOS / Arch Linux |
| **CPU** | 2 cores | 4+ cores |
| **RAM** | 2 GB | 4+ GB |
| **Disco** | 500 MB | 2+ GB |
| **Display** | 1280x720 | 1920x1080+ |
| **Browser** | Chrome 90+ | Chrome 120+ |

---

## 📦 O Que é Instalado Automaticamente

| Componente | Descrição |
|------------|-----------|
| 🎵 **Spotify + Spicetify** | Player com temas customizados |
| 📊 **Grafana + Prometheus** | Monitoramento em tempo real |
| 🌐 **Nginx** | Servidor web e proxy reverso |
| 💾 **SQLite** | Banco de dados local |
| ⚙️ **Systemd Services** | Autostart e gerenciamento |

---

## 🔗 Links Úteis

- [📂 Repositório GitHub](https://github.com/B0yZ4kr14/TSiJUKEBOX)
- [📖 Documentação Principal](https://github.com/B0yZ4kr14/TSiJUKEBOX/blob/main/docs/README.md)
- [📋 Changelog](https://github.com/B0yZ4kr14/TSiJUKEBOX/blob/main/docs/CHANGELOG.md)
- [📜 Código de Conduta](https://github.com/B0yZ4kr14/TSiJUKEBOX/blob/main/CODE_OF_CONDUCT.md)

---

## ⚔️ Licenciamento

Este software é dedicado ao **DOMÍNIO PÚBLICO** sem quaisquer restrições.

> *"Ideias são superabundantes e não-rivais. A mimese jamais configurará expropriação."*  
> — **Stephan Kinsella**

---

<div align="center">

**Desenvolvido por [B0.y_Z4kr14](https://github.com/B0yZ4kr14)** • *TSI Telecom*

**TSiJUKEBOX v4.2.0** — *A música, amplificada.*

</div>