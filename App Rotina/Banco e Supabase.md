---
tags: [app-rotina, codigo, banco]
---
# Banco e Supabase

**O que faz:** login e dados na nuvem (projeto Supabase **rotina-passo-a-passo**). O app abre rápido com os dados do celular e manda tudo pro banco por uma fila (funciona sem internet).

## Arquivos e funções
- `supabase.js`: cria o cliente (chave *publicável* no código; quem protege são as regras do banco — cada um só vê o seu).
- `auth-context.jsx`: `AuthProvider`, `signIn`, `signUp` (nome vai nos metadados), `resetPassword`, `authErrorText` (erros em português).
- `routine-store.jsx`: **coração dos dados**. `RoutineProvider` guarda o estado (`steps, goals, logs, offDays, settings, meta`) no `localStorage` (`rotina-v2-<id>`) e a fila (`rotina-fila-<id>`). `commit()` → `diffState` → fila → `flush()`. `pull()` baixa do banco (no início, ao voltar internet e ao retomar o app). Ações: `saveStep, deleteStep, toggleAlarm, saveGoal, logStep, logAnswer, undoStep, setOffDays, setSettings, syncNow`…
- `sync.js`: `DEFAULT_SETTINGS`, `diffState` (só o que mudou, inclusive apagados como "lápide" `deleted: true`), `mergeQueue`, `flushQueue` (upsert por tabela), `pullState`.
- `chat-store.js`: conversa com o assistente em `chat_messages` (fila própria).

## Tabelas (todas com `user_id`)
| Tabela | Chave | Guarda |
| --- | --- | --- |
| `profiles` | `id` | nome, tema, palavra de chamar, voz, revisão do dia, IA ligada, `settings` (json: modos, música, sons, `meta`) |
| `steps` | `user_id,id` | passo inteiro em `data` (json) |
| `goals` | `user_id,id` | meta inteira em `data` |
| `day_logs` | `user_id,date,item_id` | feito/pulei/esqueci, valor, hora |
| `off_days` | `user_id,date` | folgas e feriados |
| `chat_messages` | `user_id,id` | conversa |
Storage público `atualizacoes/` → [[Atualização do app]].

**Depende de:** [[Lógica da rotina]] (seed, missed, utils), Capacitor App (evento "resume").
**Quem depende:** praticamente tudo: [[Telas]], [[Componentes]], [[Voz e Erga-se]], [[IA Gemini]] (ações aplicam pelo store), [[Alarmes]], [[Modos]].

## Planejado, ainda não feito
- **Login pelo Google**, igual ao do [[NutriTrack]] no Base44. Hoje o login é só e-mail e senha (`auth-context.jsx`). Ainda não há código para isso.

**Cuidados**
- **Back-end sempre junto:** campo novo precisa ir em `sync.js` (rowsOf/profileRow/pullState) e, se for coluna, no Supabase.
- O SQL das tabelas e as regras (RLS) **não estão nesta pasta**: ficam no painel do Supabase (conector Supabase do Claude).
- Nada apaga de verdade: apagar = `deleted: true`.
- Não sobrescrever o estado local enquanto a fila tem coisa pendente (o `pull` já cuida).

Voltar: [[Mapa do código]]
