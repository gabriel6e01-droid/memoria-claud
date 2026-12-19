---
tags: [app-rotina, codigo, musica]
---
# Música e Spotify

**O que faz:** toca sozinho um link do Spotify no "Vou fazer agora" (alarme ou tela Hoje), ao entrar num modo ou pelo comando "toca minha playlist".

## Arquivos e funções
- `spotify.js`: `spotifyParts`, `spotifyAppUri` (https → `spotify:playlist:ID`), `spotifyWebUrl`, `isSpotifyLink`, `musicFor` (ordem: música do passo/meta → do modo ligado → playlist geral).
- `SpotifyPlayer.java`: abre o link no app do Spotify; com acesso às notificações, acha a sessão de mídia e manda tocar (`playFromUri`); senão aperta o play.
- `MusicLinkField.jsx` ([[Componentes]]): campo do link.
- Comandos de voz: música, próxima, pausa (`native.mediaKey`).

**Depende de:** [[Android nativo]].
**Quem depende:** [[Alarmes]] (`buildAlarms` põe `music`/`musicWeb`), [[Modos]], [[Voz e Erga-se]], [[IA Gemini]] (`set_music`), [[Telas]] Hoje.

**Cuidados:** só aceita link do próprio Spotify (`safeSpotifyLink`, `isSpotifyLink`).

Voltar: [[Mapa do código]]
