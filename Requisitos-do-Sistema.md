## Regras de Negócio:

1. Todo o controle deve ser realizado a partir de uma sala de comando.
2. Cada unidade da rede possui uma quantidade
diferente de elevadores.
3. Caso seja identificada uma situação de
incêndio, todos os elevadores devem
imediatamente se direcionar ao térreo e abrir
as portas.
4. Outras emergências o elevador deve se
direcionar ao andar mais próximo e parar,
abrindo as portas. Assim que todos os
passageiros saírem as portas devem ser
fechadas e o elevador permanecer parado.
5. Os elevadores devem possuir controle de carga
máxima e, caso seja excedida a capacidade
máxima de carga, o mesmo deve emitir um
aviso e parar a operação até que a situação seja
regularizada.


## Requisitos Funcionais:
1. A chamado dos elevadores é feita através de
botoeira externa, onde os usuários selecionam
o andar desejado.
2. Unidades com mais de 20 andares dividem o
serviço por elevador. Por exemplo, primeiras
10 andares são atendidos pelos elevadores A e
B e os últimos 10 andares, pelos elevadores C
e D. Tudo isso deve ser configurável na Sala de
Comando
3. Cada elevador possui um display interno,
indicando o andar em que está e os andares em
que vai parar.
4. No lado externo de cada elevador há indicador
de sentido (subindo ou descendo) e do andar
em que ele está.


## Requisitos Não Funcionais:
1. O acesso ao sistema de controle deve ser individualizado. O Usuário master pode gerenciar os usuários do sistema de controle, com seu respectivo nível de autorização.
2. Todas as ações de comando de controle devem ser registradas em logs auditáveis.
3. Alguns hotéis podem contar com andares VIP,
onde o acesso ao andar é permitido
exclusivamente através de reconhecimento
fácil pela câmera do próprio elevador.
4. Exibir Data/hora do último login dos usuários
controladores