---
tags: [app-rotina, codigo, indice]
---
# Mapa do código: App Rotina

Código em `D:\claud\_tecnico\rotina-app\app` (React + Vite + Capacitor 9, Android em Java). Versão no código: **1.5** (versionCode 15).
Projeto: [[App Rotina Passo a Passo]] · Volta: [[00 Início]]

## Como o app é montado (de fora pra dentro)
`main.jsx` → `App.jsx`: AuthProvider → (sem login: [[Telas]] Login) → RoutineProvider ([[Banco e Supabase]]) → VoiceProvider ([[Voz e Erga-se]]) → telas + barra de baixo + [[Alarmes]] (AlarmScheduler) + painel de voz.

## Áreas
| Área | Nota | Arquivos principais |
| --- | --- | --- |
| Telas | [[Telas]] | `src/pages/*.jsx` |
| Componentes | [[Componentes]] | `src/components/rotina/*`, `ui/*` |
| Lógica da rotina | [[Lógica da rotina]] | `routine-utils`, `routine-missed`, `goal-progress`, `day-query`, `log-amount`, `numbers-pt` |
| Banco e login | [[Banco e Supabase]] | `supabase.js`, `sync.js`, `routine-store.jsx`, `auth-context.jsx`, `chat-store.js` |
| IA | [[IA Gemini]] | `gemini.js`, `gemini-core.js`, `ai-helpers.js`, `assistant-prompt.js`, `app-actions.js` |
| Voz | [[Voz e Erga-se]] | `voice-context.jsx`, `voice-commands.js`, `voice-steps.js`, `listen-loop.js`, `speech-join.js` + Java |
| Modos | [[Modos]] | `modes.js`, `ModeBar`, `ModeDialog` |
| Alarmes | [[Alarmes]] | `alarms.js`, `AlarmScheduler` + Java `Alarm*` |
| Ponte Android | [[Android nativo]] | `native.js` ↔ `RotinaPlugin.java` |
| WhatsApp | [[Leitor do WhatsApp]] | `whats-speech.js` + `WhatsAppListener/WhatsReader/WhatsSpeech.java` |
| Música | [[Música e Spotify]] | `spotify.js` + `SpotifyPlayer.java` |
| Aviso de versão | [[Atualização do app]] | `update.js`, `update-utils.js`, `UpdateBanner` |
| APK | [[Build do APK]] | `android/`, `capacitor.config.json` |
| Testes | [[Testes do app]] | `tests/*.test.mjs` |

## Regra de ouro do código
Toda mudança de dado passa por `commit()` em `routine-store.jsx` → vira fila → sobe pro Supabase. Telas, voz e IA usam **as mesmas** funções do store (`saveStep`, `logStep`, `setSettings`…). Mudou o formato de um dado? Veja [[Banco e Supabase]].

## Para achar código sem ler tudo
- CodeGraph: `D:\ferramentas\npm\codegraph.cmd callers <função>` (rodar dentro da pasta do app) ou MCP `codegraph`.
- Serena: MCP `serena` (já aponta para esta pasta).
- Mapa atualizado em 18/12/2026 (110 arquivos).
