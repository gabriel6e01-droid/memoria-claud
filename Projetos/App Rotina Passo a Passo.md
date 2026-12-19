---
tags: [projeto, app-rotina]
---
# App Rotina Passo a Passo

**O que é:** app de rotina diária com passos pequenos ("primeira ação"), metas que sobem aos poucos, alarmes de verdade e assistente de voz ("Erga-se"). Começou como protótipo no Base44 e hoje é um APK Android (React + Capacitor) com Supabase, IA Gemini, login, alarmes, modos, leitor do WhatsApp e tema claro/escuro.

**Onde está**
- Código: `D:\claud\_tecnico\rotina-app\app` (pacote `br.gabriel.rotinapassoapasso`). Protótipo: `…\rotina-app\prototipo\base44`.
- APKs: `…\rotina-app\apks\` (1.0 a 1.5). Web: Netlify `passo-a-passo-diario`.
- Banco: Supabase `rotina-passo-a-passo`.
- **Abrir no VS Code:** dois cliques em `D:\claud\_tecnico\rotina-app\rotina-app.code-workspace` (abre a pasta `app`; a busca ignora `node_modules`, `dist`, build do Android e `.codegraph`).
- **Mapa do código:** [[Mapa do código]] — comece por lá, não pelo código.

## Partes do app (notas do código)
- Telas e peças: [[Telas]] · [[Componentes]]
- Dados: [[Banco e Supabase]] · [[Lógica da rotina]]
- Assistente: [[Voz e Erga-se]] · [[IA Gemini]] · [[Modos]]
- Celular: [[Android nativo]] · [[Alarmes]] · [[Leitor do WhatsApp]] · [[Música e Spotify]]
- Versões: [[Build do APK]] · [[Atualização do app]] · [[Testes do app]]

## Situação
- Última versão: **1.5** (versionCode 15): palavra de chamar escolhida ("Erga-se"), modos criáveis, WhatsApp lido com o app fechado, áudio do WhatsApp falado como duração.
- **Falta testar a 1.5 no celular.**
- **Login pelo Google: feito no código em 19/12/2026** (botão "Entrar com Google" na tela de login, Supabase OAuth com PKCE; volta no navegador e no APK pelo deep link `br.gabriel.rotinapassoapasso://login-callback`). Testado no `npm run dev` até o Supabase. **Falta:** o Gabriel criar o cliente OAuth no Google Cloud e ligar o Google no Supabase (passos em [[Banco e Supabase]]); depois testar de verdade no navegador; entra no APK só na próxima versão (`npm run build` + `npx cap sync android`).
- **Amigos: planejado, ainda não feito** (de propósito; vem depois).

## Regras
- Back-end sempre junto ([[Banco e Supabase]]).
- Testar antes de gerar o APK, e gerar uma vez só ([[Build do APK]]).
- Antes de gastar crédito: 3 opções com custo.

## Próximos passos
1. Testar a 1.5 no celular.
2. Depois (só quando o Gabriel mandar): amigos · [[NutriTrack]] dentro do app · passos por voz · área financeira · versão Windows.

Voltar: [[00 Início]]
