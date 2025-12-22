# ⚡ Instalação em Um Comando

<div align="center">

**Instale o TSiJUKEBOX Enterprise em segundos**

[![Version](https://img.shields.io/badge/version-4.2.0-blue?style=for-the-badge)](https://github.com/B0yZ4kr14/TSiJUKEBOX/blob/main/docs/CHANGELOG.md)
[![Arch Linux](https://img.shields.io/badge/Arch%20Linux-Compatible-1793d1?style=for-the-badge&logo=archlinux)](https://archlinux.org)

</div>

---

## 🚀 Comando de Instalação

```bash
curl -fsSL https://raw.githubusercontent.com/B0yZ4kr14/TSiJUKEBOX/main/scripts/install.py | sudo python3
```

### Opções de Instalação

| Modo | Comando | Descrição |
|------|---------|-----------|
| 🎵 **Completo** | `sudo python3 install.py` | Instalação padrão com todos os recursos |
| 🖥️ **Kiosk** | `sudo python3 install.py --mode kiosk` | Para bares, eventos e karaokês |
| 🖧 **Server** | `sudo python3 install.py --mode server` | Servidor headless sem interface gráfica |
| ⚡ **Auto** | `sudo python3 install.py --auto` | Instalação automática com padrões |

---

## 📋 Pré-requisitos

### Sistemas Operacionais Suportados

| Distro | Status | Notas |
|--------|--------|-------|
| **CachyOS** | ✅ Recomendado | Melhor performance |
| **Arch Linux** | ✅ Suportado | Base oficial |
| **Manjaro** | ✅ Suportado | Testado |
| **EndeavourOS** | ✅ Suportado | Testado |

### Requisitos de Hardware

| Componente | Mínimo | Recomendado |
|------------|--------|-------------|
| **CPU** | 2 cores | 4+ cores |
| **RAM** | 2 GB | 4+ GB |
| **Disco** | 500 MB | 2+ GB |
| **Display** | 1280x720 | 1920x1080+ |

---

## 🔧 O Que é Instalado

O instalador configura automaticamente:

| Componente | Descrição |
|------------|-----------|
| 🎵 **Spotify + Spicetify** | Player com temas customizados |
| 📊 **Grafana + Prometheus** | Monitoramento em tempo real |
| 🌐 **Nginx** | Servidor web e proxy reverso |
| 💾 **SQLite** | Banco de dados local |
| ⚙️ **Systemd Services** | Autostart e gerenciamento |

---

## 📝 Instalação Manual

Se preferir instalar manualmente:

```bash
# 1. Clone o repositório
git clone https://github.com/B0yZ4kr14/TSiJUKEBOX.git
cd TSiJUKEBOX

# 2. Execute o instalador
sudo python3 scripts/installer/main.py

# 3. Siga as instruções na tela
```

---

## 🐛 Solução de Problemas

### Erro: "Permission denied"

```bash
# Certifique-se de executar com sudo
sudo python3 install.py
```

### Erro: "Python not found"

```bash
# Instale o Python 3
sudo pacman -S python
```

### Erro: "curl not found"

```bash
# Instale o curl
sudo pacman -S curl
```

---

## 📚 Próximos Passos

Após a instalação:

1. [🎯 Tutorial: Primeira Configuração](Tutorial-First-Setup)
2. [🎵 Integração Spotify](Tutorial-Spotify-Integration)
3. [🖥️ Modo Kiosk](Tutorial-Kiosk-Mode)

---

<div align="center">

**Desenvolvido por [B0.y_Z4kr14](https://github.com/B0yZ4kr14)** • *TSI Telecom*

</div>
