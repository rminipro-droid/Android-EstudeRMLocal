# Evidências técnicas — compatibilidade visual Android físico/emulador

- Android recomenda usar unidades independentes de densidade (`dp`) para dimensões e `sp` para texto; pixels físicos variam conforme a densidade. Fonte: https://developer.android.com/training/multiscreen/screendensities
- React Native expõe `PixelRatio.get()` e `PixelRatio.getFontScale()`; no Android, a escala de fonte reflete a preferência em Configurações > Tela > Tamanho da fonte. Fonte: https://reactnative.dev/docs/pixelratio
- React Native informa que `Dimensions.get('window')` representa a janela visível e pode ser reduzida pelas barras de status/navegação; `useWindowDimensions` é a API preferida para componentes. Fonte: https://reactnative.dev/docs/dimensions
- NativeWind documenta diferenças entre web e React Native em `px`/`dp`, flexbox, direção padrão, estilos condicionais e `rem`; recomenda estilos explícitos. Fonte: https://www.nativewind.dev/docs/core-concepts/differences
- Expo documenta que edge-to-edge no Android faz o conteúdo desenhar atrás das barras do sistema e exige safe areas/insets para evitar sobreposição. Fonte: https://docs.expo.dev/develop/user-interface/system-bars/
- Android recomenda testar múltiplos tamanhos e densidades; o emulador redimensionável permite alternar perfis de dispositivos e densidades. Fonte: https://developer.android.com/studio/run/resizable-emulator

Conclusão de engenharia: as áreas críticas serão reestruturadas para estilos nativos explícitos, sem depender de className/NativeWind, sem `gap`/`flexWrap` em componentes de seleção e com dimensões mínimas determinísticas. Isso reduz diferenças de resolução de estilo e reflow entre web, emulador e aparelhos físicos. A validação final ainda requer APK instalado no aparelho físico.
