O sistema têm a seguinte distribuição de diretórios:
```
chess
├── Makefile
├── README.md
├── bin
├── chess
│   ├── model
│   │   ├── Pieces
│   │   └── util
│   └── view
├── include
├── obj
└── test
```
Cada um tem a seguinte funcionalidade:
* ``chess``: Diretório raiz do repositório. Nele estão os arquivos de configuração como o Makefile.
* ``chess/bin``: Esse diretório é criado após o comando ``make`` e armazena os executáveis do sistema.
* ``chess/chess``: Diretório que armazena o código fonte do sistema.
* ``chess/chess/model``: Diretório que armazena os arquivos fonte relacionados à camada de negócios.
* ``chess/chess/model/Pieces``: Diretório que armazena os arquivos fonte relacionados às peças do xadrez.
* ``chess/chess/model/Util``: Diretório que armazena arquivos fonte com funcionalidades úteis para o resto do sistema.
* ``chess/chess/view``: Diretório que armazena arquivos fonte relacionados à camada de visão. Pela falta de uma camada de controle, esses se comunicam diretamente com a camada de modelo.
* ``chess/include``: Diretório que armazena os arquivos de cabeçalho das classes utilizadas no sistema com suas devidas descrições.
* ``chess/obj``: Este diretório é criado após o comando ``make`` e armazena os arquivos ``.o`` do sistema.
* ``chess/test``: Diretório com os testes de unidade. Para executar os testes basta executar o código ``make tests`` em um terminal aberto na pasta raiz do repositório.