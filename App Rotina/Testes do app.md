---
tags: [app-rotina, codigo, testes]
---
# Testes do app

**O que faz:** testes no PC com o test runner do Node (`node:test`), na pasta `tests/` (`alias.mjs` resolve o `@/`).

| Arquivo | Cobre |
| --- | --- |
| `logica.test.mjs` | [[Lógica da rotina]] (dias, folgas, metas, esqueci) |
| `escuta.test.mjs` | [[Voz e Erga-se]] (laço da escuta, palavra de chamar) |
| `v13.test.mjs`, `v14.test.mjs` | comandos, [[IA Gemini]] e ações das versões 1.3/1.4 |
| `v15.test.mjs` | [[Modos]] editáveis, palavra "Erga-se", frase do [[Leitor do WhatsApp]] |

Como rodar (dentro da pasta do app): `node --import ./tests/alias.mjs --test tests/` (o `package.json` não tem script de teste).

Testes de voz real (áudios com a voz Maria do Windows): `D:\claud\_tecnico\rotina-app\teste-1.5\gera.ps1`.

**Cuidados:** rodar antes de qualquer [[Build do APK]].

Voltar: [[Mapa do código]]
