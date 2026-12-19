---
tags: [app-rotina, codigo, lib]
---
# Lógica da rotina (lib)

**O que faz:** as regras puras do app (sem celular, testáveis no PC). Pasta `src/lib/`.

## Arquivos e funções
- `routine-utils.js`: `dateKey`, `occursOn` (passo acontece numa data? dias da semana, datas extras, período, dias tirados, folgas), `stepsForDate`, `dayItems` (checklist de um dia), `goalAsStep`/`allSteps` (meta com dia+horário vira passo `goal:<id>`), `pickFocus` (qual passo destacar agora), `uid`.
- `routine-missed.js`: `closeMissedDays` — no fim do dia, o que ficou sem marcar vira **"esqueci"** (até 14 dias pra trás; meta de horas sem anotação = 0).
- `goal-progress.js`: `goalHistory`/`goalLevel` — meta sobe só depois de semanas inteiras batendo; `plannedDays` (padrão seg–sex).
- `day-query.js`: "qual a minha rotina amanhã?" — `targetDate`, `isDayQuestion`, `dayRoutineText`.
- `log-amount.js`: "trabalhei 12 horas" → anota na meta diária (`parseLogAmount`, sinônimos, horas↔minutos).
- `numbers-pt.js`: números falados → algarismos (`wordsToDigits`, `findAmount`: "doze e meia" = 12.5).
- `routine-seed.js`: rotina de exemplo da conta nova (Acordar 06:00, trabalho, banho, faculdade; metas Academia e Horas de trabalho; feriados de fim de ano).
- `use-now.js`, `utils.js` (`cn` das classes).

**Depende de:** nada do app (só date-fns em alguns pontos).
**Quem depende:** [[Banco e Supabase]] (store usa seed/missed/utils), [[Telas]], [[Componentes]], [[Alarmes]] (`dayItems`), [[Voz e Erga-se]] e [[IA Gemini]] (`day-query`, `log-amount`).

**Cuidados**
- Datas sempre como texto `AAAA-MM-DD` com meio-dia (`T12:00:00`) pra não errar fuso.
- Id de meta no histórico é `goal:<id>`; mudar isso quebra histórico e alarmes.
- Testado em [[Testes do app]] (`logica.test.mjs`).

Voltar: [[Mapa do código]]
