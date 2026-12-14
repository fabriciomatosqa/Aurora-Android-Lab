# Aurora Android Lab

Aplicativo Windows para gerenciar um Android virtual e testar APKs do ecossistema Aurora.

## Primeira versão — 0.1.0

Esta entrega inicial contém a interface Aurora, diagnóstico do Android SDK/ADB, leitura de dispositivos conectados, seleção de APK e instalação/atualização via `adb install -r`, além dos comandos básicos de iniciar e desligar um AVD.

> **Estado:** protótipo inicial. O instalador automático do Android SDK, criação do AVD, download da imagem de sistema e empacotamento de distribuição ainda serão concluídos. O AVD esperado pelo botão iniciar chama-se `Aurora_Pixel`.

## Requisitos de desenvolvimento
- Windows 10/11 64-bit
- Node.js 20+
- Rust stable + targets MSVC
- Microsoft C++ Build Tools / WebView2
- Android SDK (para testar instalação e emulador)

## Executar em desenvolvimento

```powershell
npm install
npm run tauri dev
```

## Compilar instalador

```powershell
npm run tauri build
```

O instalador será gerado em `src-tauri/target/release/bundle/`.

## Segurança
O app executa somente ferramentas locais do Android SDK. Não envia APKs nem dados do dispositivo para servidores externos.
