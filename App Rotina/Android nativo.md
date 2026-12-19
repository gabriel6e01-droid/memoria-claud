---
tags: [app-rotina, codigo, android]
---
# Android nativo (Java)

**O que faz:** tudo que o navegador não faz: alarmes reais, voz offline, sons, Spotify, Não perturbe, WhatsApp. Pacote `br.gabriel.rotinapassoapasso`, pasta `android/app/src/main/java/br/gabriel/rotinapassoapasso/`.

## A ponte
- JS: `src/lib/native.js` → objeto `native` (`registerPlugin("Rotina")`). Fora do celular as funções não quebram: avisam "só funciona no app instalado".
- Java: `RotinaPlugin.java` (748 l, maior arquivo Java) — um `@PluginMethod` para cada função: `scheduleAlarms`, `testAlarm`, `takeAnswers`, `status`, `openSettings`, `pickRingtone`, `pickMusic`, `previewSound`, `speak`, `voices`, `listen`, `dictate`, `keepListening`, `wakeListen`, `wakeWordCheck`, `workReader`, `playSpotify`, `setDnd`, `dndStatus`, `batteryStatus`, `whatsapp`, `mediaKey`, `openUrl`…
- `MainActivity.java`: a tela do Capacitor.

## Arquivos por área
| Área | Arquivos |
| --- | --- |
| [[Alarmes]] | `Alarms`, `AlarmReceiver`, `AlarmService`, `AlarmActivity`, `AnswerReceiver`, `BootReceiver`, `Store` |
| [[Voz e Erga-se]] | `ListenService`, `Dictation`, `DictationRules`, `VoskModel`, `WakeWords` (Vosk `vosk-android 0.3.75`) |
| [[Leitor do WhatsApp]] | `WhatsAppListener`, `WhatsReader`, `WhatsSpeech` |
| [[Música e Spotify]] | `SpotifyPlayer` |

## Permissões e serviços (`AndroidManifest.xml`)
Internet, notificações, alarme exato, tela cheia, microfone, serviços em primeiro plano (`mediaPlayback`, `microphone`), ligar com o celular, vibrar, Não perturbe (`ACCESS_NOTIFICATION_POLICY`). minSdk 26, targetSdk 37.

**Depende de:** Capacitor 9, Vosk.
**Quem depende:** [[Alarmes]], [[Voz e Erga-se]], [[Leitor do WhatsApp]], [[Música e Spotify]], [[Modos]], [[IA Gemini]] (HTTP nativo), [[Telas]] Config/Alarmes.

**Cuidados**
- Função nova = método em `RotinaPlugin.java` **e** entrada em `native.js` (com o "fallback" do navegador).
- Mexeu em Java? Só dá pra testar de verdade no celular: ver [[Build do APK]].
- Classes "puras" (`DictationRules`, `WakeWords`, `WhatsSpeech`) são testáveis no PC.

Voltar: [[Mapa do código]]
