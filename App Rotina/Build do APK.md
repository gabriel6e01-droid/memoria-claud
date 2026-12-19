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
