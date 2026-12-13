# RM Estudei Local — compilação do APK no Windows

## Requisitos

Instale no Windows:

- Node.js LTS;
- pnpm (`corepack enable` e `corepack prepare pnpm@9.12.0 --activate`);
- Android Studio;
- Android SDK Platform 36 e Android SDK Build-Tools 36.0.0;
- Android SDK Platform-Tools;
- Android SDK Command-line Tools;
- Android NDK 27.1.12297006;
- CMake 3.22.1;
- JDK completo, preferencialmente JDK 21.

No Android Studio, abra **SDK Manager** e confirme os componentes acima. Em **SDK Tools**, marque **NDK (Side by side)** e **CMake**.

## Preparação

Abra o PowerShell na pasta raiz deste projeto e execute:

```powershell
corepack enable
corepack prepare pnpm@9.12.0 --activate
pnpm install
```

Defina o caminho do SDK somente se o Android Studio não o detectar automaticamente:

```powershell
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
$env:ANDROID_SDK_ROOT = $env:ANDROID_HOME
```

Se necessário, crie `android/local.properties` com o caminho do SDK, usando barras invertidas duplicadas ou barras normais:

```properties
sdk.dir=C:/Users/SEU_USUARIO/AppData/Local/Android/Sdk
```

## Compilação do APK release

A partir da raiz do projeto:

```powershell
cd android
.\gradlew.bat assembleRelease --no-daemon
```

O APK será criado em:

```text
android\app\build\outputs\apk\release\app-release.apk
```

Para instalar em um aparelho conectado com Depuração USB habilitada:

```powershell
adb install -r android\app\build\outputs\apk\release\app-release.apk
```

A versão configurada é **2.0.2**, com `versionCode 4`. Se o aparelho ainda apresentar a instalação anterior, desinstale o APK antigo ou use `adb uninstall space.manus.estudei.local.android.t20260826232216` antes de instalar.

## Validação recomendada

Antes de compilar, valide o código JavaScript/TypeScript:

```powershell
pnpm check
pnpm test -- --run
pnpm lint
```

A compilação local no Windows deve usar os binários nativos x64/ARM64 fornecidos pelo Android Studio e pelo SDK, evitando a incompatibilidade do Sandbox ARM64 com o CMake/NDK Linux x86-64.
