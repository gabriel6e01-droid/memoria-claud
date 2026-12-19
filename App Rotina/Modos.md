---
tags: [app-rotina, codigo, modos]
---
# Modos

**O que faz:** modos do dia criados pela pessoa (1.5). Exemplos que vêm prontos: Trabalho, Academia, Descanso, Faculdade. Cada modo liga ações ao entrar: playlist do Spotify, ler o WhatsApp em voz alta, Não perturbe, a IA falar um texto.

## Arquivos e funções
- `modes.js`: `DEFAULT_MODES`, `modeList(settings)` (migra quem vem da 1.4), `findMode`, `normalizeMode`, `newModeId`, `putMode`/`dropMode`, `modeWhat`, `parseMode` ("modo leitura", "sai do modo"), `parseModeEdit` ("cria/apaga/muda o modo…"), `modeNameFrom`, `modePlan`, `addModeLog` (histórico, máx. 200), `modeAiPrompt`. Limite: 20 modos.
- `ModeBar.jsx`, `ModeDialog.jsx` → [[Componentes]].
- `voice-context.jsx` → `setMode`: liga Não perturbe, [[Leitor do WhatsApp]] (`native.workReader`), texto falado ([[IA Gemini]]) e playlist ([[Música e Spotify]]).

**Onde fica salvo:** `settings.modeList`, `settings.mode` (modo atual), `settings.modeLog` → perfil no [[Banco e Supabase]].
**Depende de:** [[Banco e Supabase]], [[Android nativo]] (Não perturbe, WhatsApp), [[Música e Spotify]].
**Quem depende:** [[Voz e Erga-se]], [[IA Gemini]] (ações `set_mode`, `create/edit/delete_mode`), [[Telas]] Hoje, Config, Histórico.

**Cuidados**
- Histórico guarda o **nome** do modo (o modo pode ser apagado depois).
- `ALIAS` ("treino" = academia) só vale se o modo existir.
- Testes: [[Testes do app]] `v15.test.mjs`.

Voltar: [[Mapa do código]]
