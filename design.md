# Plano de Interface — Estudei Local Android

## Visão de produto

O aplicativo será um planejador de estudos **offline-first**, executado integralmente no aparelho, com foco em uso individual, operação sem conta e alta legibilidade em telas **9:16**. A experiência deve privilegiar uso com uma mão, navegação curta entre telas principais e entradas rápidas para registro de estudo. A identidade visual deve transmitir organização, confiança e progresso, aproveitando os tons da marca fornecida pelo usuário.

## Lista de telas

| Tela | Objetivo principal | Conteúdo e componentes |
|---|---|---|
| Abertura | Exibir a marca por 4 segundos e preparar hidratação local | Logo central, fundo claro, nome do app e carregamento silencioso do estado local |
| Onboarding inicial | Explicar proposta local/offline e configurar preferências básicas | Mensagem curta sobre privacidade local, nome opcional, dias de estudo, fuso horário e ação para começar |
| Início | Mostrar o painel executivo do plano ativo | Cartões de tempo, constância, progresso no edital, revisões de hoje, meta semanal e últimas atividades |
| Planos | Gerenciar planos locais | Lista de planos, criar novo, arquivar, alternar plano ativo e atalhos de importação |
| Editor de plano | Configurar dados estruturais do plano | Nome, observações, imagem opcional, disciplinas, cores e tópicos |
| Planejamento | Gerar e acompanhar calendário semanal/ciclo | Assistente de configuração, sequência sugerida, calendário semanal/mensal, blocos e replanejamento |
| Registro de estudo | Inserir ou editar sessão de estudo | Data, categoria, disciplina, tópico, tempo, material, acertos, erros, páginas, videoaulas, comentários e revisões |
| Cronômetro | Registrar estudo em andamento | Tempo decorrido, disciplina/tópico atual, progresso da sessão, pausar, continuar e salvar |
| Revisões | Acompanhar pendências e histórico de revisões | Abas Programadas, Atrasadas, Ignoradas e Concluídas, com cartão do estudo de origem |
| Edital verticalizado | Controlar tópicos por disciplina | Lista expansível de disciplinas, check de teoria concluída, métricas por tópico, último estudo e links |
| Histórico | Auditar sessões registradas | Lista agrupada por data, filtros, edição, exclusão e detalhamento de páginas/vídeos/comentários |
| Estatísticas | Entregar leitura analítica do progresso | KPIs, gráficos temporais, horas por disciplina/categoria, desempenho e tabela de tópicos |
| Simulados | Registrar provas e desempenho ponderado | Lista de simulados, formulário por estilo de prova, totais e impacto no painel |
| Configurações | Ajustar comportamento local do app | Tema, dias de estudo, limites de desempenho, intervalos de revisão, notificações e exportação/importação |

## Conteúdo principal e funcionalidade por tela

Na **Abertura**, a logo enviada pelo usuário será exibida centralizada por quatro segundos, sem interação. Essa tela deve funcionar como splash controlada pelo aplicativo, complementando a splash nativa.

Na **Home**, o topo mostrará o plano ativo, seguido de cartões de resumo com tempo acumulado, constância, desempenho e progresso do edital. Logo abaixo, haverá módulos de “Revisões de hoje”, “Meta semanal”, “Próximo bloco planejado” e “Últimas atividades”. Um botão flutuante deverá oferecer acesso rápido para iniciar o cronômetro ou adicionar estudo manualmente.

Na área de **Planos**, o usuário poderá criar um plano personalizado, importar arquivo local ou abrir um catálogo local quando disponível. O **Editor de plano** deverá concentrar a modelagem de disciplinas e tópicos com edição simples, reordenação e colagem multilinha.

Na área de **Planejamento**, o usuário configurará pesos de importância e conhecimento, horas semanais e duração mínima/máxima por sessão. O resultado será apresentado em formato de cartões sequenciais e também em calendário, permitindo remanejar blocos, concluir estudo e replanejar.

Na tela de **Registro de estudo**, os campos devem estar organizados em grupos curtos, com prioridade para data, categoria, disciplina, tópico e tempo. Questões, páginas, videoaulas e comentários aparecerão em seções expansíveis para reduzir carga visual.

As telas de **Revisões**, **Edital verticalizado**, **Histórico** e **Estatísticas** deverão privilegiar leitura rápida. A navegação entre elas deve partir de uma barra inferior fixa, enquanto detalhes mais densos serão exibidos em folhas deslizantes ou seções expansíveis.

## Fluxos principais do usuário

| Fluxo | Sequência |
|---|---|
| Primeiro uso | Abertura → Onboarding inicial → Criar plano → Adicionar disciplinas/tópicos → Gerar planejamento → Início |
| Criação de plano manual | Planos → Novo plano → Editor de plano → Nova disciplina → Colar tópicos → Salvar |
| Geração de planejamento | Planejamento → Selecionar disciplinas → Ajustar pesos → Informar disponibilidade → Gerar blocos |
| Registro rápido | Home → Ação rápida → Registro de estudo → Salvar → Atualização do painel |
| Sessão com cronômetro | Home/Planejamento → Iniciar estudo → Cronômetro → Parar e salvar → Registro pré-preenchido |
| Controle de revisões | Revisões → Abrir item → Registrar revisão → Concluir → Atualização de status |
| Auditoria de progresso | Estatísticas/Histórico → Aplicar filtros → Revisar métricas → Voltar ao plano |
| Backup local | Configurações → Exportar dados → Escolher destino → Confirmar criação do arquivo |

## Navegação e interação

O aplicativo adotará uma barra inferior com cinco entradas principais: **Início**, **Planos**, **Planejamento**, **Revisões** e **Mais**. O agrupamento “Mais” abrirá acesso a Histórico, Estatísticas, Simulados e Configurações, reduzindo sobrecarga visual na navegação primária. O botão de ação rápida será contextual e visível nas telas centrais.

O padrão de interação será baseado em cartões grandes, toque confortável e feedback tátil discreto. Ações destrutivas exigirão confirmação explícita. Edições frequentes, como atualizar um bloco de estudo ou registrar revisão, deverão acontecer em folhas inferiores para reduzir quebra de contexto.

## Escolhas de cor

| Papel | Cor | Uso |
|---|---|---|
| Primária | `#1463FF` | Botões principais, destaques e progresso ativo |
| Secundária | `#19D3D3` | Revisões, status de acompanhamento e elementos auxiliares |
| Texto forte | `#0A2D6F` | Títulos, números e pontos de decisão |
| Fundo claro | `#F7FAFF` | Fundo base do app em modo claro |
| Superfície | `#FFFFFF` | Cartões e modais |
| Sucesso | `#1F9D55` | Conclusões, metas batidas e indicadores positivos |
| Alerta | `#F2A93B` | Revisões pendentes e observações |
| Erro | `#D64545` | Validações e ações destrutivas |

No modo escuro, os equivalentes devem preservar contraste e manter a percepção de marca, com fundo profundo azulado e superfícies um pouco mais claras. O uso de verde, amarelo e vermelho nunca será o único meio de comunicar estado; sempre haverá texto ou ícone auxiliar.

## Diretrizes visuais específicas

O aplicativo deve se comportar como um produto nativo de iOS/Android moderno, com hierarquia clara, espaçamento generoso e animações curtas. Os números de desempenho e tempo precisam ser visualmente proeminentes. Os formulários devem ser quebrados em blocos curtos para evitar fadiga. Tabelas densas, como edital e histórico, devem assumir versão em cartões no telefone, preservando usabilidade com uma mão.

## Decisão de branding

O nome visível recomendado para o app será **RM Estudei Local**. A logo enviada pelo usuário será reutilizada na abertura e adaptada para os ícones do aplicativo, preservando ao máximo legibilidade e identidade da marca.
