---
tags: [app-rotina, codigo, alarmes, android]
---
# Alarmes

**O que faz:** alarmes reais do Android para cada passo/meta com horário e para a "Revisão do dia" (21:30). Tocam com tela bloqueada e app fechado; a resposta (Feito / Pulei / Adiar) volta pro app e pro banco.

## Caminho
1. `alarms.js` → `buildAlarms(state)`: lista dos próximos **7 dias** (id = hash de `data|passo`), com som, música, frase falada.
2. `AlarmScheduler.jsx` (sem tela): refaz a lista sempre que a rotina muda e ao abrir; chama `native.scheduleAlarms`; puxa `native.takeAnswers` e grava com `logAnswer`.
3. Java: `Alarms.java` (`AlarmManager.setAlarmClock`) → `AlarmReceiver` → `AlarmService` (som em repetição, vibra, fala 2 vezes, tela cheia) → `AlarmActivity` (botões; "Vou fazer agora" toca a música) → `AnswerReceiver` (guarda a resposta em `Store.java`). `BootReceiver` reagenda ao ligar o celular.
4. Tela [[Telas]] Alarmes: lista, som (`SoundPicker`), permissões (alarme exato, tela cheia, notificações) e alarme de teste.

**Depende de:** [[Lógica da rotina]] (`dayItems`), [[Banco e Supabase]], [[Música e Spotify]], [[Android nativo]].
**Quem depende:** [[Telas]] Alarmes, [[Componentes]] (AlarmToggle, SoundPicker), `App.jsx`.

**Cuidados**
- Sem permissão de alarme exato, o Android pode atrasar alguns minutos.
- Ninguém respondeu: para o som e deixa aviso; no fim do dia vira "esqueci" ([[Lógica da rotina]]).
- Permissões no `AndroidManifest.xml`: `USE_EXACT_ALARM`, `USE_FULL_SCREEN_INTENT`, `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, `VIBRATE`, `WAKE_LOCK`.

Voltar: [[Mapa do código]]
