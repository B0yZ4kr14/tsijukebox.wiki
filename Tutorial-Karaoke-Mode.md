# 🎤 Modo Karaoke

<div align="center">

**Transforme seu TSiJUKEBOX em um sistema de karaoke profissional**

[![Karaoke](https://img.shields.io/badge/Karaoke-Mode-ff6b6b?style=for-the-badge&logo=microphone)](https://github.com/B0yZ4kr14/TSiJUKEBOX)
[![Lyrics](https://img.shields.io/badge/Lyrics-Sync-1DB954?style=for-the-badge)](https://github.com/B0yZ4kr14/TSiJUKEBOX)

</div>

---

## 🎯 Visão Geral

O Modo Karaoke do TSiJUKEBOX oferece uma experiência completa de karaoke com letras sincronizadas, pontuação e efeitos visuais. Ideal para bares, festas e eventos.

---

## 🚀 Ativando o Modo Karaoke

### Via Interface Web

1. Acesse `http://localhost:3000/settings`
2. Navegue até **Modos de Operação**
3. Ative **Modo Karaoke**

### Via Linha de Comando

```bash
# Iniciar em modo karaoke
tsijukebox --mode karaoke

# Ou via instalador
sudo python3 install.py --mode kiosk --karaoke
```

---

## 🎵 Recursos do Modo Karaoke

| Recurso | Descrição | Status |
|---------|-----------|--------|
| **Letras Sincronizadas** | Letras em tempo real com destaque | ✅ |
| **Pontuação** | Sistema de pontuação por precisão | ✅ |
| **Fila de Cantores** | Gerenciamento de fila de participantes | ✅ |
| **Efeitos Visuais** | Animações e efeitos de fundo | ✅ |
| **Controle de Tom** | Ajuste de tom da música | ✅ |
| **Modo Dueto** | Suporte para duas vozes | ✅ |

---

## 📺 Interface do Karaoke

### Tela Principal

A tela de karaoke exibe:

| Elemento | Posição | Descrição |
|----------|---------|-----------|
| **Letras** | Centro | Texto da música com destaque |
| **Próxima Linha** | Abaixo | Preview da próxima linha |
| **Pontuação** | Topo direito | Pontuação atual |
| **Progresso** | Inferior | Barra de progresso da música |
| **Fila** | Lateral | Lista de próximos cantores |

### Controles

| Tecla | Ação |
|-------|------|
| `Space` | Play/Pause |
| `↑/↓` | Ajustar tom |
| `←/→` | Avançar/Voltar 10s |
| `F` | Fullscreen |
| `N` | Próxima música |
| `Q` | Mostrar/Ocultar fila |

---

## 🎨 Personalização

### Temas de Karaoke

| Tema | Descrição |
|------|-----------|
| **Classic** | Fundo escuro com letras brancas |
| **Neon** | Cores neon vibrantes |
| **Party** | Efeitos de festa animados |
| **Minimal** | Design limpo e minimalista |

### Configurar Tema

```bash
# Via configuração
nano ~/.config/tsijukebox/karaoke.json
```

```json
{
  "theme": "neon",
  "font_size": "large",
  "show_score": true,
  "show_queue": true,
  "effects": {
    "particles": true,
    "glow": true
  }
}
```

---

## 📝 Fontes de Letras

O TSiJUKEBOX busca letras de múltiplas fontes:

| Fonte | Prioridade | Tipo |
|-------|------------|------|
| **Spotify Lyrics** | 1 | Sincronizadas |
| **Musixmatch** | 2 | Sincronizadas |
| **Genius** | 3 | Estáticas |
| **Local Files** | 4 | LRC/SRT |

### Adicionar Letras Locais

```bash
# Formato LRC
[00:12.00]Primeira linha da música
[00:15.50]Segunda linha da música

# Salvar em
~/.local/share/tsijukebox/lyrics/artista-musica.lrc
```

---

## 🎯 Sistema de Pontuação

| Precisão | Pontos | Descrição |
|----------|--------|-----------|
| **Perfeito** | 100 | Timing exato |
| **Ótimo** | 80 | Pequeno desvio |
| **Bom** | 50 | Desvio moderado |
| **Ok** | 20 | Desvio grande |
| **Miss** | 0 | Fora do timing |

---

## 👥 Gerenciamento de Fila

### Adicionar Cantor

1. Clique em **Adicionar à Fila**
2. Digite o nome do cantor
3. Selecione a música
4. Confirme

### Reorganizar Fila

Arraste e solte para reorganizar a ordem dos cantores.

---

## 🔧 Solução de Problemas

### Letras não aparecem

1. Verifique a conexão com internet
2. Certifique-se de que a música tem letras disponíveis
3. Tente adicionar letras locais (LRC)

### Sincronização incorreta

```bash
# Ajustar offset de sincronização
# Via configuração
{
  "lyrics_offset_ms": 500
}
```

### Áudio dessincronizado

1. Verifique a latência do sistema de áudio
2. Ajuste o buffer de áudio nas configurações

---

## 📚 Próximos Passos

| Documento | Descrição |
|-----------|-----------|
| [🖥️ Modo Kiosk](Tutorial-Kiosk-Mode) | Configurar modo kiosk |
| [🎵 Integração Spotify](Tutorial-Spotify-Integration) | Configurar Spotify |
| [🎨 Temas](Config-Themes) | Personalizar aparência |

---

<div align="center">

**Desenvolvido por [B0.y_Z4kr14](https://github.com/B0yZ4kr14)** • *TSI Telecom*

</div>
