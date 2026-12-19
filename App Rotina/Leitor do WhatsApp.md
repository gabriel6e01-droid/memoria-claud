---
tags: [app-rotina, codigo, whatsapp, android]
---
# Leitor do WhatsApp

**O que faz:** lê em voz alta as mensagens novas do WhatsApp (pessoal e Business) nos modos com "Ler WhatsApp" ligado — **até com o app fechado** (1.5). Também responde ao comando "lê o WhatsApp". Nada sai do celular.

## Caminho
1. `WhatsAppListener.java` (NotificationListenerService): recebe só notificações do WhatsApp; evita repetidas. Precisa de **"Acesso às notificações"** liberado.
2. `WhatsReader.java` (serviço com aviso fixo): fila de mensagens; espera o app terminar de falar/ouvir; fechar o app **não** para a leitura.
3. `WhatsSpeech.java` e `src/lib/whats-speech.js` (**mesma regra nos dois**): `whatsLine` — áudio "🎤 Mensagem de voz (0:24)" vira "Fulano mandou um áudio de 24 segundos"; foto, vídeo, figurinha; grupo "Família: João" → "João, no grupo Família".
4. JS: `native.workReader(on)` (ligado pelo [[Modos]]), `native.whatsapp()`/`clearWhatsapp()` (comando de voz em `voice-context.jsx` → `readWhatsapp`).

**Depende de:** [[Android nativo]], [[Modos]] (liga/desliga), [[Voz e Erga-se]] (solta o microfone enquanto lê).
**Quem depende:** [[Modos]], [[Voz e Erga-se]], [[Telas]] Config (botão de acesso às notificações).

**Cuidados**
- Mudou a frase falada? Mude **os dois** arquivos (Java e JS) e rode [[Testes do app]] (`v15`).
- O mesmo acesso às notificações é usado pelo [[Música e Spotify]].

Voltar: [[Mapa do código]]
