## Regras de Negócio:
1. Todo o controle deve ser realizado a partir de uma sala de comando.
2. Cada unidade da rede possui uma quantidade diferente de elevadores.
3. Em caso de incêndio, todos os elevadores devem imediatamente se direcionar ao térreo e abrir as portas.
4. Em outras emergências o elevador deve se direcionar ao andar mais próximo e parar, abrindo as portas. Assim que todos os passageiros saírem as portas devem ser fechadas e o elevador permanecer parado.
5. Os elevadores devem possuir controle de carga máxima e, caso seja excedida a capacidade máxima de carga, o mesmo deve emitir um aviso e parar a operação até que a situação seja regularizada.
6. Unidades com mais de 20 andares dividem o serviço por elevador (zoneamento).
7. Alguns andares podem ser definidos como VIP, com acesso restrito.

## Requisitos Funcionais:
1. A chamada dos elevadores é feita através de botoeira externa, onde os usuários selecionam o andar desejado.
2. Sistema deve permitir configuração de zoneamento de elevadores na sala de comando (Ex: primeiros 10 andares atendidos pelos elevadores A e B, últimos 10 andares pelos elevadores C e D).
3. Cada elevador possui um display interno, indicando o andar em que está e os andares em que vai parar.
4. No lado externo de cada elevador há indicador de sentido (subindo ou descendo) e do andar em que ele está.
5. Sistema deve realizar controle de acesso através de reconhecimento facial para andares VIP.
6. Sistema deve permitir gerenciamento de usuários e níveis de autorização pelo usuário master.
7. Sistema deve exibir data/hora do último login dos usuários controladores.

## Requisitos Não Funcionais:
1. O sistema deve possuir controle de acesso individualizado para usuários.
2. Todas as ações de comando de controle devem ser registradas em logs auditáveis.
3. O sistema deve ter alta disponibilidade (24/7).
4. O sistema deve ter tempo de resposta adequado para o reconhecimento facial.
5. A interface do sistema deve ser intuitiva e de fácil utilização.
6. O sistema deve garantir a segurança e integridade dos dados.
7. O sistema deve ter redundância para funções críticas.