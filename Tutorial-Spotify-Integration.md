# 🎵 Integração Spotify

<div align="center">

**Configure o Spotify com TSiJUKEBOX Enterprise**

[![Spotify](https://img.shields.io/badge/Spotify-Premium-1DB954?style=for-the-badge&logo=spotify)](https://spotify.com)
[![Spicetify](https://img.shields.io/badge/Spicetify-Enabled-ff6b6b?style=for-the-badge)](https://spicetify.app)

</div>

---

## 📋 Pré-requisitos

| Requisito | Descrição |
|-----------|-----------|
| **Conta Spotify** | Premium recomendado para streaming completo |
| **Spotify Desktop** | Instalado automaticamente pelo instalador |
| **Spicetify CLI** | Instalado automaticamente pelo instalador |

---

## 🚀 Configuração Automática

Se você usou o instalador, o Spotify já está configurado. Caso contrário:

```bash
# Instalar Spotify
sudo pacman -S spotify-launcher

# Instalar Spicetify
curl -fsSL https://raw.githubusercontent.com/spicetify/spicetify-cli/master/install.sh | sh

# Aplicar tema TSiJUKEBOX
spicetify config current_theme TSiJUKEBOX
spicetify apply
```

---

## 🔐 Autenticação

### 1. Obter Credenciais da API

1. Acesse [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. Crie um novo aplicativo
3. Copie o **Client ID** e **Client Secret**

### 2. Configurar no TSiJUKEBOX

```bash
# Via interface web
# Acesse: http://localhost:3000/settings/spotify

# Ou via arquivo de configuração
nano ~/.config/tsijukebox/spotify.json
```

```json
{
  "client_id": "seu_client_id",
  "client_secret": "seu_client_secret",
  "redirect_uri": "http://localhost:3000/callback"
}
```

---

## 🎨 Temas Spicetify

O TSiJUKEBOX inclui temas personalizados:

| Tema | Descrição |
|------|-----------|
| **TSiJUKEBOX Dark** | Tema escuro padrão |
| **TSiJUKEBOX Light** | Tema claro |
| **TSiJUKEBOX Neon** | Tema com cores neon |
| **TSiJUKEBOX Minimal** | Tema minimalista |

### Trocar Tema

```bash
spicetify config current_theme "TSiJUKEBOX Neon"
spicetify apply
```

---

## 🎧 Recursos Disponíveis

| Recurso | Status | Descrição |
|---------|--------|-----------|
| **Streaming** | ✅ | Reprodução de músicas |
| **Playlists** | ✅ | Acesso a playlists |
| **Letras** | ✅ | Letras sincronizadas |
| **Spotify Connect** | ✅ | Controle remoto |
| **Modo Offline** | ✅ | Cache de músicas |
| **Crossfade** | ✅ | Transição suave |

---

## 🔧 Solução de Problemas

### Spotify não abre

```bash
# Reinstalar Spotify
sudo pacman -Rns spotify-launcher
sudo pacman -S spotify-launcher
```

### Spicetify não aplica tema

```bash
# Restaurar e reaplicar
spicetify restore backup
spicetify backup apply
```

### Erro de autenticação

1. Verifique as credenciais no Dashboard do Spotify
2. Certifique-se de que o `redirect_uri` está correto
3. Limpe o cache: `rm -rf ~/.cache/tsijukebox/spotify`

---

## 📚 Próximos Passos

- [📺 YouTube Music](Tutorial-YouTube-Music)
- [🎤 Modo Karaoke](Tutorial-Karaoke-Mode)
- [🖥️ Modo Kiosk](Tutorial-Kiosk-Mode)

---

<div align="center">

**Desenvolvido por [B0.y_Z4kr14](https://github.com/B0yZ4kr14)** • *TSI Telecom*

</div>
