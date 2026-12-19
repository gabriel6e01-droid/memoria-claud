---
tags: [projeto, app-rotina]
---
# App Rotina Passo a Passo

**O que é:** app de rotina diária com passos pequenos ("primeira ação"), metas que sobem aos poucos, alarmes de verdade e assistente de voz ("Erga-se"). Começou como protótipo no Base44 e hoje é um APK Android (React + Capacitor) com Supabase, IA Gemini, login, alarmes, modos, leitor do WhatsApp e tema claro/escuro.

**Onde está**
- Código: `D:\claud\_tecnico\rotina-app\app` (pacote `br.gabriel.rotinapassoapasso`). Protótipo: `…\rotina-app\prototipo\base44`.
- APKs: `…\rotina-app\apks\` (1.0 a 1.6). Web: Netlify `passo-a-passo-diario`.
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
- Última versão: **1.6** (versionCode 16, 19/12/2026): **saiu com o login pelo Google** (botão "Entrar com Google"; volta ao app pelo deep link `br.gabriel.rotinapassoapasso://login-callback`, conferido no manifesto do APK). Mesma chave de antes (`C:\Users\playg\.android\debug.keystore`, SHA-256 cc9baa80…), instala por cima da 1.5. 184 testes ok. APK em `apks\rotina-1.6.apk` (sha256 40c68c83…).
- **Publicação da 1.6:** o Storage do Supabase (`atualizacoes`) **não aceita mais envio com a chave pública** (erro de RLS), então não dá pra repetir o caminho da 1.5 (2 partes de 40 MB + `versao-partes.json`). A 1.6 vai **no próprio site do Netlify**: pasta `publicacao-1.6\site` (página nova + `versao.json` + APK em 8 partes de 10 MB; a página junta as partes, confere o sha256 e entrega `rotina-1.6.apk`). **No ar desde 19/12/2026** (deploy 6b2604cc…): página mostra 1.6 e o download completo bate o sha256 (testado local e no site). O aviso de atualização dentro do app (que lê o Storage) continua mostrando a 1.5.
- **GitHub Actions montado (19/12/2026):** a cada envio do código, o GitHub gera o APK assinado e publica a página (detalhes em [[Build do APK]]). Falta o Gabriel criar o repositório, colar os 2 Secrets e fazer o primeiro envio.
- Antes da 1.6, a página do site ainda lia o `versao.json` do Storage, que estava na **1.2**.
- **Falta testar no celular:** o login Google no APK (abrir o Google, voltar pro app logado) e a instalação por cima da 1.5.
- Login pelo Google feito no código em 19/12/2026 e testado no navegador pelo Gabriel (funcionou; o Google já está ligado no Supabase). Detalhes em [[Banco e Supabase]].
- **Amigos: planejado, ainda não feito** (de propósito; vem depois).

## Regras
- Back-end sempre junto ([[Banco e Supabase]]).
- Testar antes de gerar o APK, e gerar uma vez só ([[Build do APK]]).
- Antes de gastar crédito: 3 opções com custo.

## Próximos passos
1. Testar a 1.6 no celular (login Google no APK).
2. Depois (só quando o Gabriel mandar): amigos · [[NutriTrack]] dentro do app · passos por voz · área financeira · versão Windows.

Voltar: [[00 Início]]
