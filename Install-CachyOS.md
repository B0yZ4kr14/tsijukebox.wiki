# 🐧 Instalação no CachyOS

<div align="center">

**Guia completo de instalação do TSiJUKEBOX no CachyOS**

[![CachyOS](https://img.shields.io/badge/CachyOS-Recommended-6B8E23?style=for-the-badge&logo=linux)](https://cachyos.org)
[![Arch](https://img.shields.io/badge/Arch%20Based-Compatible-1793d1?style=for-the-badge&logo=archlinux)](https://archlinux.org)

</div>

---

## 🎯 Por que CachyOS?

O CachyOS é a distribuição recomendada para o TSiJUKEBOX por diversos motivos:

| Vantagem | Descrição |
|----------|-----------|
| **Performance** | Kernel otimizado com patches de performance |
| **Estabilidade** | Base Arch com curadoria de pacotes |
| **Compatibilidade** | Suporte nativo a todas as dependências |
| **Atualizações** | Rolling release com pacotes atualizados |
| **Openbox** | Suporte nativo ao gerenciador de janelas Openbox |

---

## 📋 Pré-requisitos

### Hardware Mínimo

| Componente | Requisito |
|------------|-----------|
| **CPU** | x86_64, 2+ cores |
| **RAM** | 2 GB (4 GB recomendado) |
| **Disco** | 20 GB livre |
| **Display** | 1280x720 mínimo |

### Download do CachyOS

1. Acesse [cachyos.org](https://cachyos.org)
2. Baixe a ISO mais recente
3. Crie um pendrive bootável com Ventoy ou Rufus

---

## 🚀 Instalação do CachyOS

### 1. Boot pelo Pendrive

Inicie o computador pelo pendrive e selecione **CachyOS**.

### 2. Instalação do Sistema

Durante a instalação, selecione:

| Opção | Recomendação |
|-------|--------------|
| **Desktop** | Openbox (para kiosk) ou KDE/GNOME |
| **Kernel** | linux-cachyos (padrão) |
| **Bootloader** | systemd-boot ou GRUB |
| **Particionamento** | Automático ou manual |

### 3. Pós-instalação

```bash
# Atualizar sistema
sudo pacman -Syu

# Instalar dependências básicas
sudo pacman -S git python curl wget
```

---

## 🎵 Instalação do TSiJUKEBOX

### Método 1: One-Command (Recomendado)

```bash
curl -fsSL https://raw.githubusercontent.com/B0yZ4kr14/TSiJUKEBOX/main/scripts/install.py | sudo python3
```

### Método 2: Manual

```bash
# Clone o repositório
git clone https://github.com/B0yZ4kr14/TSiJUKEBOX.git
cd TSiJUKEBOX

# Execute o instalador
sudo python3 scripts/installer/main.py
```

### Opções de Instalação

| Modo | Comando | Uso |
|------|---------|-----|
| **Completo** | `sudo python3 install.py` | Desktop pessoal |
| **Kiosk** | `sudo python3 install.py --mode kiosk` | Bar/Evento |
| **Server** | `sudo python3 install.py --mode server` | Headless |

---

## 🖥️ Configuração do Openbox (Kiosk)

Para uso em modo kiosk, configure o Openbox:

### 1. Instalar Openbox

```bash
sudo pacman -S openbox obconf tint2
```

### 2. Configurar Autostart

```bash
mkdir -p ~/.config/openbox
nano ~/.config/openbox/autostart
```

```bash
# ~/.config/openbox/autostart
# Desabilitar screensaver
xset s off
xset -dpms
xset s noblank

# Iniciar TSiJUKEBOX em fullscreen
tsijukebox --fullscreen &
```

### 3. Configurar Login Automático

```bash
sudo nano /etc/lightdm/lightdm.conf
```

```ini
[Seat:*]
autologin-user=seu_usuario
autologin-session=openbox
```

---

## 🔧 Configurações Adicionais

### Áudio

```bash
# Instalar PipeWire (recomendado)
sudo pacman -S pipewire pipewire-pulse pipewire-alsa wireplumber

# Ou PulseAudio
sudo pacman -S pulseaudio pulseaudio-alsa
```

### Bluetooth (Opcional)

```bash
sudo pacman -S bluez bluez-utils
sudo systemctl enable bluetooth
sudo systemctl start bluetooth
```

### Touchscreen (Opcional)

```bash
# Calibração de touchscreen
sudo pacman -S xinput_calibrator
xinput_calibrator
```

---

## 📊 Monitoramento

O instalador configura automaticamente:

| Serviço | Porta | Descrição |
|---------|-------|-----------|
| **Grafana** | 3001 | Dashboards |
| **Prometheus** | 9090 | Métricas |
| **Node Exporter** | 9100 | Métricas do sistema |

Acesse: `http://localhost:3001`

---

## 🐛 Solução de Problemas

### Erro: "pacman: command not found"

Certifique-se de estar usando CachyOS ou outra distro baseada em Arch.

### Erro: "Permission denied"

```bash
# Execute com sudo
sudo python3 install.py
```

### Spotify não inicia

```bash
# Reinstalar Spotify
sudo pacman -Rns spotify-launcher
sudo pacman -S spotify-launcher
```

### Tela preta no Openbox

```bash
# Verificar logs
journalctl -xe

# Reinstalar drivers de vídeo
sudo pacman -S xf86-video-intel  # Intel
sudo pacman -S nvidia            # NVIDIA
sudo pacman -S xf86-video-amdgpu # AMD
```

---

## 📚 Próximos Passos

| Documento | Descrição |
|-----------|-----------|
| [🎯 Primeira Configuração](Tutorial-First-Setup) | Configurar o sistema |
| [🎵 Integração Spotify](Tutorial-Spotify-Integration) | Configurar Spotify |
| [🖥️ Modo Kiosk](Tutorial-Kiosk-Mode) | Configurar modo kiosk |
| [⚙️ Configuração de Shell](Shell-Configuration) | Personalizar shell |

---

<div align="center">

**Desenvolvido por [B0.y_Z4kr14](https://github.com/B0yZ4kr14)** • *TSI Telecom*

</div>
