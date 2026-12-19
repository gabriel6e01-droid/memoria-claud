---
tags: [app-rotina, codigo, versao]
---
# Atualização do app

**O que faz:** avisa no topo quando há versão nova. Lê o arquivo público `versao.json` no Storage do Supabase (pasta `atualizacoes/`), no máximo 1 vez por dia.

## Arquivos
- `update-utils.js`: `UPDATE_URL`, `safeUpdateUrl` (só aceita link https do próprio Supabase do app), `parseVersionInfo`, `shouldOffer`.
- `update.js`: `checkUpdate`, `installedVersion` (versionCode do APK), `dismissUpdate` ("Agora não"), `showUpdateBanner`.
- `UpdateBanner.jsx`: "Baixar" abre o link no navegador; o Android instala por cima sem perder dados.
- Formato do `versao.json`: `{"versionCode":12,"versionName":"1.2","url":"…/atualizacoes/passo-a-passo-1.2-….apk","tamanho":"5,0 MB","notas":"…"}`. Exemplos em `D:\claud\_tecnico\rotina-app\publicacao-1.1` e `publicacao-1.2`.

**Depende de:** [[Android nativo]] (`App.getInfo`, HTTP), [[Banco e Supabase]] (Storage).
**Quem depende:** `App.jsx`, [[Telas]] Config (botão "Procurar atualização"), [[Build do APK]] (publicar = subir APK + `versao.json`).

**Cuidados:** o `versionCode` do `versao.json` precisa ser maior que o do APK instalado, senão o aviso não aparece.

Voltar: [[Mapa do código]]
