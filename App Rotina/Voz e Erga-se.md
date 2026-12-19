---
tags: [app-rotina, codigo, voz]
---
# Voz e "Erga-se"

**O que faz:** assistente de voz. Espera a palavra de chamar (padrão "Erga"; na 1.5 a pessoa escolhe, ex.: **"Erga-se"**) sem internet, ouve a pergunta, responde falando e executa comandos.

## Caminho de uma fala
1. **Espera da palavra** — `ListenService.java` (aviso fixo "Rotina ouvindo") + Vosk offline (`VoskModel.java`, gramática de `WakeWords.java`). Só com o app aberto/em segundo plano.
2. **Ouve a pergunta** — `Dictation.java` (Vosk, sem bipe; para com ~3 s calado ou "pronto"); jeito antigo: reconhecimento do Google em laço (`listen-loop.js`, `speech-join.js` junta pedaços).
3. **Decide** — `voice-context.jsx` → `parseCommand` (`voice-commands.js`): `modeEdit`, `mode`, `goal`, `create`, `day`, comandos fixos (feito, pulei, desmarca, o que eu faço agora, o que já fiz, música, próxima, pausa, WhatsApp, parar de ouvir) ou `chat` (→ [[IA Gemini]]).
4. **Responde** — `native.speak` (voz do Android); a escuta pausa enquanto fala (`ECHO_MS`).

## Arquivos
- `voice-context.jsx` (775 l): `VoiceProvider`/`useVoice` — fala, rascunho de passos ("Posso fazer? sim/não"), modos, música, WhatsApp, IA, escuta contínua, troca da palavra de chamar.
- `voice-commands.js`: frases fixas, `findWake`/`afterWakeWord` (tolera 1 letra), frases animadas (`nowLine`, `doneLine`…), `speechProblem`.
- `voice-steps.js` (406 l): "cria café às 6h30 sem alarme…" → passos sem IA (`parseSteps`, `findTime`, `adjustDraft`, `validateAiSteps`).
- `listen-loop.js`, `speech-join.js`: tempos de espera e junção de pedaços.
- Java: `ListenService`, `Dictation`, `DictationRules`, `VoskModel`, `WakeWords` → [[Android nativo]].

**Depende de:** [[IA Gemini]], [[Banco e Supabase]], [[Lógica da rotina]], [[Modos]], [[Leitor do WhatsApp]], [[Música e Spotify]], [[Android nativo]].
**Quem depende:** [[Telas]] Hoje, Assistente, Config; [[Componentes]] VoiceOverlay, ModeBar, TopBar.

**Cuidados**
- Palavra que o modelo offline não conhece: a escuta volta pra "Erga" e avisa (`wakeWordCheck`).
- Bateria "otimizada" pode matar a escuta em segundo plano (Config tem o botão).
- Testes de áudio com voz Maria: `D:\claud\_tecnico\rotina-app\teste-1.5\gera.ps1`. Testes de lógica: [[Testes do app]] (`escuta.test.mjs`).
- Fechar o app **para** a escuta (de propósito); o leitor do WhatsApp continua.

Voltar: [[Mapa do código]]
