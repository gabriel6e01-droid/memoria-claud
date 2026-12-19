---
tags: [app-rotina, codigo, telas]
---
# Telas

**O que faz:** as 8 telas do app (`src/pages/`). Rotas em `App.jsx` (HashRouter): `/` Hoje, `/rotina`, `/metas`, `/alarmes`, `/historico`, `/assistente`, `/config`. Login aparece quando não há conta entrada.

| Tela | Arquivo | O que mostra | Usa |
| --- | --- | --- | --- |
| Hoje | `Hoje.jsx` | passo de agora/próximo, checklist, metas do dia, barra de modos, resumo de período | NowCard, StepRow, DateBar, RangeSummary, GoalsToday, ModeBar; `useVoice` (tocar música no "Vou fazer agora") |
| Rotina | `Rotina.jsx` | lista de passos, semana padrão, calendário de um dia (abre em amanhã) | StepDialog, DayPicker, DateChooser, AlarmToggle |
| Metas | `Metas.jsx` | metas progressivas | GoalCard, GoalDialog |
| Alarmes | `Alarmes.jsx` | lista de alarmes, som de cada um, permissões do Android, alarme de teste | `buildAlarms`, `native.status/testAlarm`, SoundPicker |
| Histórico | `Historico.jsx` | dias com feito/pulei/esqueci + modos usados | HistoryDay, `logName` |
| Assistente | `Assistente.jsx` | conversa com a IA / painel HUD | HudCore, HudPanels, `useVoice` |
| Configurações | `Config.jsx` (279 l) | nome, tema, voz, palavra de chamar, música, modos, WhatsApp, IA (chave + "Testar a IA"), bateria, Não perturbe, atualização | ModeDialog, `gemini`, `update`, muitos `native.*` |
| Login | `Login.jsx` | entrar, criar conta, esqueci a senha, **Entrar com Google** (19/12/2026) | `useAuth` |

**Depende de:** [[Banco e Supabase]] (`useRoutine`, `useAuth`), [[Lógica da rotina]], [[Componentes]], [[Voz e Erga-se]] (`useVoice`).
**Quem depende:** só o `App.jsx`.

**Cuidados**
- Tela não grava direto no banco: chama as ações do `useRoutine()`.
- `Config.jsx` é a tela mais cheia; mexer em IA → [[IA Gemini]]; palavra de chamar → [[Voz e Erga-se]]; modos → [[Modos]]; WhatsApp → [[Leitor do WhatsApp]].

Voltar: [[Mapa do código]]
