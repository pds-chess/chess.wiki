As principais dificuldades ao produzir esse sistema surgiram no estágio de planejamento e estruturação das classes. Isto é, definir quais classes nosso sistema deveria ter e quais métodos deveriam estar disponíveis em suas interfaces.

Várias mudanças foram feitas desde o primeiro planejamento para garantir boas práticas de programação como Responsabilidade única e Encapsulamento.

Um exemplo desses obstáculos é o requisito funcional de promover um peão assim que esse alcançar o final oposto do tabuleiro. Inicialmente, isso foi transformado em um método dentro da classe ``Match`` que iria conferir a posição do peão e requisitar uma entrada do usuário por console para transformar uma peça. Após muitas discussões, foi criado um novo método público que verifica se uma promoção é necessária que é chamado na interface com o usuário. Dessa forma, interações com o usuário foram completamente encarregadas à classe ``Console`` que envia as entradas do usuário para a camada de modelo.

Também foi necessário muitas correções devido à alocações dinâmicas de memória que geraram muitos erros de acesso indevido, mas que foram corrigidos após estudar os casos de erro.