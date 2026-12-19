---
tags: [app-rotina, codigo, componentes]
---
# Componentes

**O que faz:** pedaços de tela reutilizados. `src/components/rotina/` (do app) e `src/components/ui/` (botão, diálogo, calendário, select, switch… no estilo shadcn/Radix).

## Principais e quem usa
| Componente | Para quê | Usado em |
| --- | --- | --- |
| `StepDialog` | criar/editar passo (dias, datas, som, música) | [[Telas]] Rotina |
| `GoalDialog` / `GoalCard` / `GoalProgress` | criar meta, cartão e gráfico (barra = feito, linha = alvo) | Metas |
| `GoalsToday` | metas do dia (horas não cobram em folga) | Hoje |
| `NowCard`, `StepRow`, `DayProgress` | passo de agora, linha do checklist, barra do dia | Hoje |
| `DateBar`, `DateChooser`, `DayPicker`, `RangeSummary` | andar entre dias, escolher dias/período, resumo | Hoje, Rotina |
| `ModeBar`, `ModeDialog` | barra de modos e criar/editar modo | Hoje, Config → [[Modos]] |
| `SoundPicker`, `AlarmToggle` | som do alarme (toque ou música do celular), sininho | Alarmes, Rotina, diálogos → [[Alarmes]] |
| `MusicLinkField` | link do Spotify do passo/meta/modo | diálogos → [[Música e Spotify]] |
| `AlarmScheduler` | (sem tela) reagenda alarmes e traz respostas do alarme | `App.jsx` → [[Alarmes]] |
| `VoiceOverlay`, `HudCore`, `HudPanels`, `ParticleField` | painel em tela cheia da voz (anéis, bolinhas, dados do dia) | `App.jsx`, Assistente → [[Voz e Erga-se]] |
| `TopBar`, `BottomNav`, `PageTitle`, `ThemeSync`, `UpdateBanner` | topo, navegação, tema claro/escuro, aviso de versão | `App.jsx` → [[Atualização do app]] |

**Depende de:** [[Banco e Supabase]] (`useRoutine`), [[Lógica da rotina]], [[Android nativo]] (`native.*` em SoundPicker, ModeDialog, AlarmScheduler).
**Quem depende:** [[Telas]].

**Cuidados**
- Tema claro/escuro: `ThemeSync` lê `settings.theme` (salvo no banco).
- `ModeDialog` liga/desliga o leitor do WhatsApp na hora se o modo editado estiver ativo.

Voltar: [[Mapa do código]]
