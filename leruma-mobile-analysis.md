# Análise da referência Leruma e aplicação no RM Estudei Local

## O que foi observado

A página oficial apresenta o Leruma como uma plataforma de organização de estudos que transforma um conteúdo programático em uma sequência de sessões. O fluxo principal começa pela escolha do conteúdo, passa pela definição do tempo disponível e termina com uma indicação objetiva do próximo estudo. A página também descreve replanejamento quando a semana muda, revisões programadas, cronômetro com registro, histórico e um centro de recuperação de revisões. [1]

Na versão móvel, as capturas oficiais mostram uma interface vertical, clara e orientada à próxima ação. O cabeçalho é compacto e usa menu, ajuda, tema e perfil. A Home combina seletor de plano ou conteúdo, cartão de progresso, mensagem curta de orientação, cartão da próxima sessão e indicadores de revisões. O planejamento apresenta um resumo da semana, alternância entre visualização diária e semanal, navegação entre semanas e uma grade de sessões/revisões. [2] [3]

As outras telas seguem o mesmo padrão: o ciclo mostra a volta atual, o próximo bloco e revisões do dia; o edital/conteúdo mostra progresso por disciplina e busca; o centro de revisões oferece uma quantidade de tempo, monta uma missão ordenada e conduz uma revisão por vez; o histórico usa filtros, busca, métricas e registros cronológicos. O layout usa cards empilhados, bordas suaves, cor roxa como ação primária, chips para filtros e estados de progresso bastante explícitos. [4] [5] [6] [7]

## Compatibilidade com o RM Estudei Local

A maior parte do comportamento é compatível com a proposta local e offline. O RM Estudei Local já possui planos, disciplinas, tópicos, planejamento semanal, modo de ciclo, revisões, centro de recuperação, cronômetro, registros, histórico, filtros por plano e calendário. Não foi incorporado o catálogo de concursos, a sincronização entre dispositivos, a atualização de edital por IA nem o índice de competitividade, porque esses itens dependem de conteúdo externo, conta ou processamento remoto e não são necessários para o modo local.

## Implementação realizada

A Home recebeu um cartão de **Próxima sessão/Próximo bloco** baseado no primeiro bloco pendente do plano filtrado. O cartão identifica o plano, disciplina, tópico, duração e data, e possui a ação direta **Iniciar sessão**, preservando o fluxo local de registro. O cartão usa a mesma linguagem visual da referência: informação resumida, estado destacado, duração visível e uma única ação primária.

A implementação reaproveita o seletor de planos e a agenda já existentes. Dessa forma, a escolha de “Todos os planos” continua controlando os dados exibidos, enquanto a escolha de um plano mostra somente a próxima sessão daquele plano. A funcionalidade permanece baseada no armazenamento local existente.

## Conclusão

É possível implementar o padrão de experiência observado sem trocar a tecnologia ou criar backend. O melhor cenário é uma adaptação incremental: Home orientada à próxima ação, planejamento com resumo semanal e ciclo, revisões com missão de recuperação e histórico com filtros. Essa estratégia entrega o benefício visual e funcional da referência sem introduzir dependências externas nem comprometer a execução offline.

## Referências

[1]: https://www.leruma.com.br/ "Leruma — página oficial e descrição das funcionalidades"
[2]: https://www.leruma.com.br/assets/dentro-home-celular.webp "Leruma — Home no celular"
[3]: https://www.leruma.com.br/assets/dentro-planejamento-celular.webp "Leruma — Planejamento no celular"
[4]: https://www.leruma.com.br/assets/dentro-ciclo-celular.webp "Leruma — Ciclo de estudos no celular"
[5]: https://www.leruma.com.br/assets/dentro-revisoes-celular.webp "Leruma — Centro de revisões no celular"
[6]: https://www.leruma.com.br/assets/dentro-edital-celular.webp "Leruma — Conteúdo programático no celular"
[7]: https://www.leruma.com.br/assets/dentro-historico-celular.webp "Leruma — Histórico no celular"
