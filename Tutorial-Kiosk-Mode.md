# 🖥️ Modo Kiosk

<div align="center">

**Configure o TSiJUKEBOX para uso em ambientes públicos**

[![Kiosk](https://img.shields.io/badge/Kiosk-Mode-ff6b6b?style=for-the-badge)](https://github.com/B0yZ4kr14/TSiJUKEBOX)
[![Openbox](https://img.shields.io/badge/Openbox-WM-333333?style=for-the-badge)](http://openbox.org)

</div>

---

## 🎯 Visão Geral

O Modo Kiosk transforma o TSiJUKEBOX em um sistema dedicado para uso público, ideal para bares, restaurantes, eventos e karaokês. Neste modo, o sistema inicia automaticamente em tela cheia e restringe o acesso a funções administrativas.

---

## 🚀 Instalação em Modo Kiosk

### Via Instalador

```bash
sudo python3 install.py --mode kiosk
```

### Opções Adicionais

| Opção | Descrição |
|-------|-----------|
| `--kiosk` | Ativa modo kiosk |
| `--fullscreen` | Inicia em tela cheia |
| `--no-cursor` | Oculta cursor do mouse |
| `--autostart` | Configura autostart no boot |

---

## ⚙️ Configuração do Openbox

O modo kiosk utiliza o Openbox como gerenciador de janelas por sua leveza e configurabilidade.

### Instalar Openbox

```bash
sudo pacman -S openbox obconf
```

### Configurar Autostart

```bash
mkdir -p ~/.config/openbox
nano ~/.config/openbox/autostart
```

```bash
#!/bin/bash
# Desabilitar screensaver e DPMS
xset s off
xset -dpms
xset s noblank

# Ocultar cursor após 3 segundos de inatividade
unclutter -idle 3 &

# Iniciar TSiJUKEBOX em fullscreen
tsijukebox --fullscreen --kiosk &
```

### Configurar rc.xml

```bash
nano ~/.config/openbox/rc.xml
```

```xml
<applications>
  <application name="tsijukebox">
    <fullscreen>yes</fullscreen>
    <decor>no</decor>
    <focus>yes</focus>
  </application>
</applications>
```

---

## 🔐 Segurança do Kiosk

### Restrições Padrão

| Recurso | Status | Descrição |
|---------|--------|-----------|
| **Alt+Tab** | ❌ Desabilitado | Impede troca de janelas |
| **Alt+F4** | ❌ Desabilitado | Impede fechamento |
| **Ctrl+Alt+Del** | ❌ Desabilitado | Impede logout |
| **Terminal** | ❌ Bloqueado | Acesso via senha admin |
| **Settings** | 🔒 Protegido | Requer autenticação |

### Configurar Senha de Admin

```bash
tsijukebox-admin set-password
```

---

## 📺 Configurações de Display

### Resolução Recomendada

| Tipo | Resolução | Aspecto |
|------|-----------|---------|
| **Mínimo** | 1280x720 | 16:9 |
| **Recomendado** | 1920x1080 | 16:9 |
| **Touchscreen** | 1920x1080 | 16:9 |

### Configurar Display

```bash
# Verificar displays disponíveis
xrandr

# Configurar resolução
xrandr --output HDMI-1 --mode 1920x1080

# Rotação (para displays verticais)
xrandr --output HDMI-1 --rotate left
```

---

## 🖱️ Touchscreen

### Calibração

```bash
# Instalar ferramenta de calibração
sudo pacman -S xinput_calibrator

# Executar calibração
xinput_calibrator
```

### Gestos Touch

| Gesto | Ação |
|-------|------|
| **Tap** | Selecionar |
| **Swipe Left/Right** | Navegar músicas |
| **Swipe Up** | Abrir fila |
| **Swipe Down** | Fechar modal |
| **Long Press** | Menu de contexto |

---

## 🔄 Autostart no Boot

### Configurar Login Automático

```bash
sudo nano /etc/lightdm/lightdm.conf
```

```ini
[Seat:*]
autologin-user=kiosk
autologin-session=openbox
```

### Criar Usuário Kiosk

```bash
sudo useradd -m -G audio,video kiosk
sudo passwd kiosk
```

---

## 📊 Monitoramento

O modo kiosk inclui monitoramento automático:

| Métrica | Descrição |
|---------|-----------|
| **Uptime** | Tempo de operação |
| **CPU/RAM** | Uso de recursos |
| **Network** | Status da conexão |
| **Playback** | Estatísticas de reprodução |

Acesse o dashboard em: `http://localhost:3001`

---

## 🐛 Solução de Problemas

### Tela preta no boot

```bash
# Verificar logs
journalctl -xe

# Verificar driver de vídeo
lspci | grep VGA
```

### Touchscreen não responde

```bash
# Verificar dispositivo
xinput list

# Recalibrar
xinput_calibrator
```

### Sistema travado

Pressione `Ctrl+Alt+F2` para acessar terminal virtual e reinicie:

```bash
sudo systemctl restart tsijukebox
```

---

## 📚 Próximos Passos

| Documento | Descrição |
|-----------|-----------|
| [🎤 Modo Karaoke](Tutorial-Karaoke-Mode) | Configurar karaoke |
| [🐧 Instalação CachyOS](Install-CachyOS) | Setup completo |
| [🎵 Integração Spotify](Tutorial-Spotify-Integration) | Configurar Spotify |

---

<div align="center">

**Desenvolvido por [B0.y_Z4kr14](https://github.com/B0yZ4kr14)** • *TSI Telecom*

</div>
