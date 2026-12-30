# Trombadinha Android

Projeto Android nativo com WebView para empacotar o jogo HTML como APK.

## Como gerar o APK

O GitHub Actions compila automaticamente quando o arquivo `app/src/main/assets/index.html` estiver no repositório. O APK será publicado como artefato na aba Actions.

## Código do jogo

Copie o conteúdo completo de `Trombadinha_etapa4.html` para `app/src/main/assets/index.html`. O HTML original deve permanecer completo, incluindo scripts e recursos embutidos.

## Build

Abra a aba **Actions**, selecione **Build Android APK** e execute **Run workflow**. Baixe `Trombadinha-debug-apk` nos artefatos da execução.