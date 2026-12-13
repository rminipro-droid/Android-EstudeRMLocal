# RM Estudei Local

Aplicativo Android de planejamento de estudos com armazenamento local, calendário, registro de sessões, cronômetro, revisões e importação de planos por CSV/XLSX. O projeto está na versão **2.0.2** e foi organizado para funcionar sem conta, sem backend de dados e sem sincronização automática.

![Arquitetura do aplicativo](docs/images/arquitetura.png)

## O que está entregue

- Planos independentes, com disciplinas, cores, tópicos e progresso.
- Filtro por plano na tela inicial e em áreas de planejamento.
- Agenda semanal com atividades planejadas e revisões identificadas por plano.
- Geração de planejamento por horizonte de 1 a 365 dias.
- Distribuição baseada em disponibilidade, importância, conhecimento e tópicos pendentes.
- Registro de estudo com categoria, disciplina, tópicos, tempo, acertos, erros, páginas, material e comentários.
- Cronômetro com pausa, retomada e preenchimento das informações ao concluir.
- Revisões programadas e missões de recuperação.
- Cadastro de categorias em **Mais → Configurações**.
- Importação de CSV, XLS e XLSX com acompanhamento de validação e resultado.
- Modelo CSV e modelos XLSX em `assets/templates/`.
- Backup e restauração manual em JSON.
- Notificações locais opcionais para revisões.
- Componentes críticos de seleção e botões com `StyleSheet` nativo explícito para reduzir divergências entre web e APK.
- Safe areas superior e inferior configuradas para edge-to-edge no Android.

## Privacidade e modo offline

Os dados de planos, disciplinas, tópicos, blocos, registros, revisões, simulados e configurações são persistidos no `AsyncStorage` do aparelho. O armazenamento usa a chave local `rm_estudei_local_v1`.

O aplicativo não depende de login para estudar. A pasta `server/` permanece no repositório por compatibilidade com o template Expo/Webdev, mas o fluxo de estudo e os dados do usuário são locais. Não há sincronização automática com servidor.

## Imagens e documentação

- `docs/images/arquitetura.png`: diagrama da arquitetura local e dos fluxos principais.
- `android-rendering-diagnosis.md`: diagnóstico da divergência de renderização entre web e APK.
- `docs/codigo-fonte-completo-comentado-por-fases.md`: descrição do código por fases.
- `docs/gerar-apk-gradle-local.md`: procedimento detalhado de build por Gradle.
- `BUILD-WINDOWS.md`: procedimento resumido para Windows.
- `leruma-mobile-analysis.md`: análise das referências de produto usadas no planejamento de melhorias.

## Stack

| Camada | Tecnologia |
|---|---|
| Aplicativo | Expo SDK 54, React Native 0.81, React 19 |
| Navegação | Expo Router |
| Estilos | React Native `StyleSheet` nos componentes críticos e NativeWind no restante do projeto |
| Persistência local | `@react-native-async-storage/async-storage` |
| Dados e regras | TypeScript em `lib/` |
| Planilhas | `xlsx`, com leitura web por `Blob`/`ArrayBuffer` e leitura nativa compatível |
| Testes | Vitest |
| Android | Gradle, Android SDK, JDK e NDK configurados no projeto nativo |

## Estrutura do repositório

```text
app/                         Rotas e telas Expo Router
  (tabs)/                    Início, planos, planejamento, revisões e Mais
  add-record.tsx             Registro de sessão e bloco planejado
  timer.tsx                  Cronômetro
  calendar.tsx               Calendário completo
  plan/[id].tsx              Cadastro e edição de plano
  settings.tsx               Categorias, aparência, notificações e backup
components/                  Componentes visuais compartilhados
lib/                         Estado local, regras de calendário, planilhas e métricas
assets/images/               Ícones, splash e imagens do aplicativo
assets/templates/            Modelos CSV/XLSX para importação
android/                     Projeto nativo Android para build local
scripts/                     Scripts auxiliares de importação e ambiente
tests/                       Testes de regras de negócio e importação
docs/                        Guias técnicos e imagens da documentação
```

## Requisitos para desenvolvimento

- Node.js LTS ou superior compatível com Expo SDK 54.
- pnpm 9.12.0.
- JDK 17 ou superior compatível com o Gradle instalado.
- Android Studio para gerar APK local.
- Android SDK Platform, Build-Tools, Platform-Tools, Command-line Tools, NDK e CMake conforme `BUILD-WINDOWS.md`.

## Instalação

Na raiz do projeto:

```bash
corepack enable
corepack prepare pnpm@9.12.0 --activate
pnpm install --frozen-lockfile
```

## Executar o preview web

```bash
pnpm run dev:metro
```

O comando abre o bundler web Metro na porta `8081`. Para executar o conjunto configurado do template, que também inicia o servidor auxiliar, use:

```bash
pnpm run dev
```

O modo web serve para inspeção visual e testes de interface. A execução Android física deve ser validada com um APK gerado a partir do código nativo.

## Validação antes de gerar o APK

```bash
pnpm check
pnpm lint
pnpm test
```

Os testes cobrem métricas de estudo, calendário, recuperação, importação CSV/XLSX e compatibilidade do fluxo de leitura no navegador.

## Gerar APK de teste no Windows

Abra o PowerShell na raiz do projeto:

```powershell
corepack enable
corepack prepare pnpm@9.12.0 --activate
pnpm install --frozen-lockfile
pnpm check
pnpm lint
pnpm test
cd android
.\\gradlew.bat assembleDebug --no-daemon
```

O APK será criado em:

```text
android\\app\\build\\outputs\\apk\\debug\\app-debug.apk
```

Instale em um aparelho com Depuração USB autorizada:

```powershell
adb install -r android\\app\\build\\outputs\\apk\\debug\\app-debug.apk
```

Para gerar release:

```powershell
cd android
.\\gradlew.bat assembleRelease --no-daemon
```

O resultado será `android\\app\\build\\outputs\\apk\\release\\app-release.apk`. Para distribuição, configure uma chave própria e não publique o keystore.

## Versão e identificação do APK

- Versão do aplicativo: `2.0.2`.
- `versionCode`: `4`.
- Package Android: `space.manus.estudei.local.android.t20260826232216`.
- Arquivo principal de configuração: `app.config.ts`.

Se o aparelho mantiver uma instalação anterior, remova-a antes do teste ou confirme no Android que a versão instalada é `2.0.2` e o `versionCode` é `4`.

## Importação de planos

O modelo oficial está em:

```text
assets/templates/modelo_importacao_rm_estudei.csv
assets/templates/modelo_importacao_rm_estudei.xlsx
```

As colunas aceitas são:

```text
plano,objetivo,observacoes,meta_semanal_minutos,sessao_minima_minutos,sessao_maxima_minutos,dias_estudo,disciplina,cor_disciplina,importancia,conhecimento,topico,percentual
```

Regras principais:

- `plano`: nome do plano.
- `objetivo`: finalidade livre do plano.
- `observacoes`: notas do plano.
- `meta_semanal_minutos`, `sessao_minima_minutos` e `sessao_maxima_minutos`: números inteiros.
- `dias_estudo`: dias separados por `|`, usando `0` para domingo e `6` para sábado.
- `cor_disciplina`: cor hexadecimal, por exemplo `#1463FF`.
- `importancia`, `conhecimento` e `percentual`: valores de `0` a `100`.
- `disciplina` e `topico`: textos que serão agrupados no plano.

Para CSV, salve o arquivo em UTF-8. O importador informa a etapa de leitura, validação, gravação e o motivo de uma falha. Se o seletor for cancelado, nenhuma alteração é realizada.

## Diagnóstico de compatibilidade Android

Os controles de seleção que apresentavam texto invisível no APK foram migrados para componentes nativos com dimensões, fundo, borda, ícone de confirmação, sublinhado e cores explícitas. Os botões usam alvos de toque de pelo menos `48dp`.

A agenda semanal usa cartões brancos com bordas explícitas e textos pretos para evitar branco sobre branco. A ação de cronômetro e o botão `Registrar` ficam no fluxo normal da Home, com espaço inferior para não sobrepor a navegação do Android.

O diagnóstico completo está em [`android-rendering-diagnosis.md`](android-rendering-diagnosis.md).

## Publicar no GitHub

Antes de publicar, confirme que arquivos locais e segredos não estão sendo adicionados:

```bash
git status --short
git diff -- .gitignore app.config.ts README.md
```

O `.gitignore` exclui `node_modules`, caches, logs, `android/local.properties`, keystores e builds. Não publique tokens, senhas, arquivos `.env` ou credenciais do ambiente Manus. Para criar o primeiro commit do código-fonte:

```bash
git add .
git commit -m "docs: preparar código-fonte do RM Estudei Local 2.0.2"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
git push -u origin main
```

Se o repositório já tiver um remoto configurado, use `git remote -v` para conferi-lo e faça `git push origin main` somente depois de revisar o diff.

## Limitações conhecidas

O APK final depende do Android SDK, Gradle, JDK, NDK e CMake instalados na máquina que executa o build. O Sandbox usado para validação possui o código, o bundle web e os testes, mas não fornece todos os binários nativos necessários para gerar um APK instalável. O procedimento local acima é a rota recomendada para gerar e instalar o APK.

## Licença

Defina a licença do repositório antes da publicação pública. O projeto não inclui uma licença de código aberto por padrão.
