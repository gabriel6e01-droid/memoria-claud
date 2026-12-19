---
tags: [app-rotina, codigo, build]
---
# Build do APK

**O que faz:** transforma o app (React) em APK Android com Capacitor.

## Peças
- `package.json`: `npm run build` (Vite → pasta `dist/`).
- `capacitor.config.json`: `appId` `br.gabriel.rotinapassoapasso`, nome "Rotina Passo a Passo", `webDir: dist`.
- `android/app/build.gradle`: **versionCode 15 / versionName "1.5"**, release com `minifyEnabled true` (ProGuard), Vosk 0.3.75. `android/variables.gradle`: minSdk 26, targetSdk 37.
- Caminho usual: `npm run build` → `npx cap sync android` → Gradle (`android/gradlew.bat assembleRelease`/`assembleDebug`).

## Onde ficam as versões
- APKs: `D:\claud\_tecnico\rotina-app\apks\rotina-1.0.apk` … `rotina-1.5.apk`; cópia em `D:\claud\_tecnico\rotina-app\Rotina-Passo-a-Passo.apk`.
- Publicações: `publicacao-1.1/1.2/1.3` (com `versao.json`), testes `teste-1.4`, `teste-1.5`.
- Versões web no Netlify (`passo-a-passo-diario`). Aviso no app → [[Atualização do app]].

**Depende de:** todo o código ([[Mapa do código]]), [[Android nativo]].

**Cuidados (regras do Gabriel)**
- **Testar antes de gerar o APK, e gerar uma vez só.**
- Subir `versionCode` e `versionName` a cada versão.
- Back-end junto ([[Banco e Supabase]]).
- Antes de gastar crédito: 3 opções com custo.
- Não sei qual chave de assinatura (keystore) é usada: conferir antes de gerar uma release nova.

Voltar: [[Mapa do código]]

## GitHub Actions (montado em 19/12/2026)
- Arquivo: `.github/workflows/apk-e-site.yml` no repositório **privado** `gabriel6e01-droid/rotina-app` (código em `D:\claud\_tecnico\rotina-app\app`, branch `main`).
- A cada envio pra `main` (ou à mão em Actions > Run workflow): `npm test` → `npm run build` → `npx cap sync android` → `assembleDebug` assinado com a mesma chave da 1.5/1.6 → confere o certificado (SHA-256 cc9baa80…) e o deep link `login-callback` → `scripts/montar-site.mjs` (8 partes de 10 MB + `versao.json`) → `netlify deploy --prod` no site passo-a-passo-diario → baixa do site e confere o sha256.
- A página usa o modelo `site/` (index.html, netlify.toml, **notas.txt = texto "o que mudou"**). Pra lançar versão nova: subir `versionCode`/`versionName` no `android/app/build.gradle`, trocar `site/notas.txt` e enviar. Sem subir a versão, o site republica a mesma versão.
- Secrets do GitHub (o Gabriel cola; o Claude nunca vê): `DEBUG_KEYSTORE_BASE64` (o `debug.keystore` em base64) e `NETLIFY_AUTH_TOKEN`. O ID do site fica no workflow (não é segredo).
- `build.gradle`: se existir a variável `ROTINA_KEYSTORE`, assina com ela; no PC nada muda (conferido com `signingReport`: mesmo certificado).
- `.gitignore` deixa fora `.env`, keystores, `local.properties`, `node_modules`, builds, `.codegraph`, `.serena`. Primeiro commit local: 6f8da1e (conferido sem segredo).
- O aviso de atualização dentro do app ainda lê o Storage do Supabase (parado na 1.5); o Actions não mexe nele.
