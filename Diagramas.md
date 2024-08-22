Diagrama de Casos de Uso para Aplicativo de Táxi

Este diagrama de casos de uso ilustra as interações principais entre o Passageiro e o sistema do aplicativo de táxi. O Passageiro pode realizar várias ações, como Solicitar Corrida, Chamada de Emergência, Receber Promoções, e Atualizar Perfil. O caso de uso central, Solicitar Corrida, inclui diversas funcionalidades adicionais que são obrigatoriamente executadas como parte do processo, indicadas pela relação <<include>>. Isso inclui verificar a localização do passageiro, exibir motoristas próximos, processar o pagamento, adicionar paradas durante a viagem, e oferecer o acompanhamento em tempo real da corrida. Após o término da corrida, o passageiro pode fornecer feedback e avaliação para o motorista, representado por uma relação <<extend>>, que é acionada após a conclusão da corrida.

Este diagrama também destaca que certas ações, como a Solicitação de Permissão de Localização, são necessárias para que o processo de solicitação de corrida ocorra, evidenciando a importância de cada etapa para o fluxo de trabalho eficiente do aplicativo.

![UseCase Diagram0](https://github.com/user-attachments/assets/71d82d09-469a-464f-89b7-8321da8a4b6d)

Diagrama de Atividades para o Processo de Solicitação de Corrida

Este diagrama de atividades representa o fluxo de trabalho completo desde a solicitação de uma corrida até a finalização e feedback no aplicativo de táxi. O fluxo começa com o passageiro solicitando a corrida, seguida pela verificação do perfil do passageiro. Se o perfil não estiver completo ou verificado, o fluxo retorna ao passageiro para que ele atualize ou complete as informações. Uma vez verificado, a solicitação é enviada aos motoristas próximos.

Após o envio, o sistema aguarda a aceitação do motorista. Caso a corrida seja aceita, o acompanhamento em tempo real começa. Durante a viagem, o passageiro pode adicionar paradas, que são processadas pelo sistema. Ao final da corrida, o sistema calcula automaticamente o valor da viagem, seguido pelo pagamento e a oportunidade de fornecer feedback e avaliação.

O diagrama destaca pontos de decisão importantes, como a verificação do perfil do passageiro e a aceitação da corrida pelo motorista, que determinam os caminhos subsequentes no fluxo. O processo é finalizado com a avaliação e o feedback, garantindo um ciclo de melhoria contínua dos serviços prestados.

![Activity Diagram0](https://github.com/user-attachments/assets/0d5cfab5-4bda-4319-94ad-498951af1f90)
