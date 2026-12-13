# Diagnóstico de divergência visual Android APK vs simulador

## Evidências oficiais consultadas

- React Native Pressable: https://reactnative.dev/docs/pressable
  - `style` pode ser função baseada em `pressed`; `hitSlop` amplia área de toque, mas não ultrapassa os limites do pai; `android_ripple` é específico do Android.
- Expo Safe areas: https://docs.expo.dev/develop/user-interface/safe-areas/
  - Conteúdo pode ser encoberto por status bar, notch e home/navigation indicator. `react-native-safe-area-context` fornece `SafeAreaView` e `useSafeAreaInsets`.
- Expo System bars: https://docs.expo.dev/develop/user-interface/system-bars/
  - Com edge-to-edge no Android, é necessário aplicar safe areas para evitar sobreposição com barras do sistema.
- NativeWind overview: https://www.nativewind.dev/docs
  - Estilos são compilados para `StyleSheet.create` em plataformas nativas e usam CSS no web; estados condicionais e pipeline de estilo podem divergir entre plataformas.

## Diagnóstico baseado no código e capturas

1. O APK não apresenta falha geral de botões: `AppButton` usa `StyleSheet.create`, `TouchableOpacity`, cores explícitas e minHeight 48; esses botões aparecem nas capturas.
2. Os elementos problemáticos são principalmente `Chip`/filtros/dias/modos. A captura mostra texto branco ou área branca onde deveria existir o texto do estado selecionado. Isso é compatível com APK antigo/cacheado ou com divergência de estilo condicional do pipeline NativeWind/web, não com limitação de renderização do Manus.
3. O código atual de `Chip` já usa cores nativas explícitas: selecionado `#0A4EBA` com texto branco e borda `#061E52`; portanto, se o APK ainda mostra chips invisíveis, ele provavelmente não foi recompilado a partir do commit que contém essa implementação, ou o bundle/instalação é de uma versão anterior.
4. `app.config.ts` ativa `android.edgeToEdgeEnabled: true`. O código usa `SafeAreaView` com edge inferior e tab bar com altura/padding próprios. As capturas também mostram conteúdo da agenda chegando à região da tab bar, sinal de que telas roláveis e a barra inferior precisam ser verificadas em conjunto. Isso é um problema real de inset/layout, independente dos chips.
5. `Chip` recebe a propriedade `color`, mas atualmente não a utiliza. Isso não explica texto invisível, mas é uma inconsistência funcional que deve ser corrigida ou removida.

## Conclusão

A causa mais provável é combinação de APK desatualizado/artefato antigo com controles de seleção que historicamente dependiam de estilos condicionais, somada a edge-to-edge e cálculo de safe area. A solução definitiva é padronizar todos os controles visuais críticos em `StyleSheet` nativo explícito, remover dependência de classes web nesses componentes, validar a versão/`versionCode` dentro do APK e recompilar com limpeza completa. Depois, revisar tab bar e scroll content padding com insets reais.
