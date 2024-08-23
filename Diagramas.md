### Diagrama de Casos de Uso para Aplicativo de Táxi-waxi

Este diagrama de casos de uso demonstra as interações essenciais entre o **Passageiro **e o sistema do aplicativo de táxi. As principais ações disponíveis para o passageiro incluem ****Solicitar Corrida**, Chamada de Emergência, Receber Promoções e Atualizar Perfil.**

O caso de uso central, **Solicitar Corrida**, abrange várias funcionalidades críticas que são automaticamente executadas como parte do processo, indicadas pela relação include. Entre essas funcionalidades estão:

* Verificar Localização do Passageiro
* Exibir Motoristas Próximos
* Processar Pagamento
* Adicionar Paradas Durante a Viagem
* Acompanhar a Corrida em Tempo Real

Após a conclusão da corrida, o passageiro pode fornecer feedback e avaliação para o motorista, representado por uma relação extend, que é acionada após a finalização da viagem.

Além disso, o diagrama destaca que algumas ações, como a Solicitação de Permissão de Localização, são indispensáveis para que o processo de solicitação de corrida ocorra corretamente, sublinhando a importância de cada etapa para a eficiência do fluxo de trabalho do aplicativo.

![UseCase Diagram0](https://github.com/user-attachments/assets/71d82d09-469a-464f-89b7-8321da8a4b6d)

### Diagrama de Atividades para o Processo de Solicitação de Corrida

Este diagrama de atividades descreve o fluxo completo, desde a solicitação de uma corrida até sua conclusão e feedback no aplicativo de táxi. O processo começa com o passageiro solicitando uma corrida, seguido pela verificação do perfil do usuário.

Caso o perfil esteja incompleto ou não verificado, o fluxo retorna ao passageiro para que ele atualize ou complete as informações necessárias. Uma vez verificado, a solicitação é enviada aos motoristas disponíveis nas proximidades.

Em seguida, o sistema aguarda a aceitação da corrida por um motorista. Quando aceita, o acompanhamento em tempo real da corrida é iniciado. Durante a viagem, o passageiro tem a opção de adicionar paradas, que são então processadas pelo sistema.

Ao final da corrida, o valor da viagem é calculado automaticamente. O processo é concluído com o pagamento e a possibilidade de fornecer feedback e avaliação.

O diagrama também destaca pontos de decisão importantes, como a verificação do perfil do passageiro e a aceitação da corrida pelo motorista, que determinam os próximos passos no fluxo. A etapa final de avaliação e feedback assegura um ciclo contínuo de melhoria nos serviços prestados.

![Activity Diagram0](https://github.com/user-attachments/assets/0d5cfab5-4bda-4319-94ad-498951af1f90)
