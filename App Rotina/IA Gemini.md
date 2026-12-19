---
tags: [app-rotina, codigo, ia]
---
# IA Gemini

**O que faz:** conversa livre e "a IA mexe no app" (cria/edita passos, metas, modos, alarmes, folgas…). Usa a chave Gemini que a própria pessoa cola em Configurações (fica **só no celular**, `Preferences` "gemini-chave"; nunca no código nem no banco). Não existe `ai.js`: a IA está dividida em 5 arquivos.

## Arquivos e funções
- `gemini-core.js`: `runGemini` — tenta só modelos **flash-lite** (`gemini-3.5`, `3.1`, `2.5-flash-lite`), 15 s por modelo, 30 s no total; repete sem "thinking" ou com mais tokens; se os nomes sumirem, descobre pela lista da chave. `buildBody`, `readAnswer`, `completeSentences`.
- `gemini.js`: `askGemini` (no celular usa `CapacitorHttp`), `testGemini` (botão "Testar a IA"), `getApiKey`/`setApiKey`; lembra o último modelo que funcionou.
- `ai-helpers.js`: mensagens amigáveis (`AI_MESSAGES`), `friendlyAiError`, `redactKey` (esconde a chave), `localAnswer` (hora, data, "obrigado" sem IA), `cleanAnswer` (máx. 3 frases faladas), `buildHistory`, `pickModel`.
- `assistant-prompt.js`: `assistantPrompt` — explica o app inteiro + dados reais (passos, metas, folgas, modos). Resposta **sempre JSON** `{say, actions}`.
- `app-actions.js` (479 l): `normalizeAction` confere cada ação; `planFromReply`, `describeActions`/`planSpeech` (fala o que vai mudar e pergunta "Posso fazer?"), `applyActions` **só depois do "sim"**, `answerPending`, `titleProblem`/`fixTitles` (título até 5 palavras, primeira ação até 8).
- Tipos de ação: `create/edit/delete_step`, `create/edit/delete_goal`, `set_alarm`, `set_sound`, `mark`, `unmark`, `add/remove_off_day`, `skip_day`, `show_day`, `set_music`, `set_mode`, `create/edit/delete_mode`, `set_setting`.

**Depende de:** [[Banco e Supabase]] (aplica pelas mesmas ações do store), [[Lógica da rotina]] (`day-query`, `log-amount`), [[Modos]], [[Música e Spotify]], [[Android nativo]] (`isNative`, HTTP nativo).
**Quem depende:** [[Voz e Erga-se]] (`voice-context` chama tudo), [[Telas]] Config e Assistente.

**Cuidados**
- Nada é salvo sem o "sim" da pessoa.
- Ação nova = mexer em `ACTION_TYPES`, `normalizeAction`, `describeAction`, `applyActions` **e** no texto do `assistantPrompt`; depois testar ([[Testes do app]] `v13/v14/v15`).
- Comandos simples (feito, pulei, modo…) funcionam **sem IA e sem internet** ([[Voz e Erga-se]]).

Voltar: [[Mapa do código]]
