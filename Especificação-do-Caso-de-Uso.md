# Especificações de Casos de Uso - Sistema de Controle de Elevadores



### <a name="uc-01"></a>UC-01: Logar no Sistema
| Aspecto | Descrição |
|---------|-----------|
| Função | Permitir acesso individualizado ao sistema de controle de elevadores na sala de comando conforme nível de autorização |
| Atores | - Administrador do Sistema<br>- Operador<br>- Passageiro |
| Pré-condições | - Usuário deve estar cadastrado no sistema<br>- Sistema deve estar operacional |
| Pós-Condição | - Usuário autenticado com acesso às funcionalidades conforme seu perfil<br>- Data/hora do último login registrada (para usuários controladores) |
| Fluxo Principal | 1. Usuário acessa o sistema na sala de comando<br>2. Sistema apresenta tela de login<br>3. Usuário insere suas credenciais<br>4. Sistema valida as credenciais<br>5. Sistema registra data/hora do login (para usuários controladores)<br>6. Sistema libera acesso conforme nível de autorização do usuário |
| Fluxo Alternativo | 1. Recuperação de senha:<br>&nbsp;&nbsp;1.1. Usuário seleciona "Esqueci senha"<br>&nbsp;&nbsp;1.2. Sistema solicita identificação<br>&nbsp;&nbsp;1.3. Sistema envia link de recuperação por email |
| Fluxo de Exceção | 1. Credenciais inválidas:<br>&nbsp;&nbsp;1.1. Sistema informa erro de autenticação<br>&nbsp;&nbsp;1.2. Sistema retorna à tela de login<br>2. Sistema indisponível:<br>&nbsp;&nbsp;2.1. Sistema exibe mensagem de erro<br>&nbsp;&nbsp;2.2. Sistema registra falha |

### <a name="uc-02"></a>UC-02: Gerenciar Usuários
| Aspecto | Descrição |
|---------|-----------|
| Função | Permitir ao Administrador do Sistema gerenciar usuários e seus respectivos níveis de autorização no sistema de controle de elevadores |
| Atores | - Administrador do Sistema |
| Pré-condições | - Administrador deve estar autenticado no sistema<br>- Sistema deve estar operacional |
| Pós-Condição | - Usuários e níveis de autorização atualizados<br>- Ações registradas em logs auditáveis |
| Fluxo Principal | 1. Administrador acessa o módulo de gerenciamento de usuários<br>2. Sistema apresenta lista de usuários cadastrados<br>3. Administrador seleciona ação desejada (cadastrar/editar/excluir usuário)<br>4. Administrador define/altera nível de autorização<br>5. Sistema registra alterações em log<br>6. Sistema salva as alterações |
| Fluxo Alternativo | 1. Alteração em massa:<br>&nbsp;&nbsp;1.1. Administrador seleciona múltiplos usuários<br>&nbsp;&nbsp;1.2. Sistema solicita confirmação<br>&nbsp;&nbsp;1.3. Sistema aplica alterações |
| Fluxo de Exceção | 1. Erro ao salvar alterações:<br>&nbsp;&nbsp;1.1. Sistema exibe mensagem de erro<br>&nbsp;&nbsp;1.2. Sistema mantém dados anteriores<br>2. Tentativa de excluir único administrador:<br>&nbsp;&nbsp;2.1. Sistema bloqueia operação<br>&nbsp;&nbsp;2.2. Sistema exibe mensagem de erro |

### <a name="uc-03"></a>UC-03: Monitorar Elevadores
| Aspecto | Descrição |
|---------|-----------|
| Função | Permitir o monitoramento dos elevadores através da sala de comando, visualizando status, posição e indicadores de cada elevador da unidade |
| Atores | - Administrador do Sistema<br>- Operador |
| Pré-condições | - Usuário deve estar autenticado no sistema<br>- Sistema deve estar operacional |
| Pós-Condição | - Status dos elevadores monitorados<br>- Ações de monitoramento registradas em logs auditáveis |
| Fluxo Principal | 1. Usuário acessa o módulo de monitoramento de elevadores<br>2. Sistema exibe status atual de todos os elevadores da unidade<br>3. Sistema apresenta informações de cada elevador:<br>&nbsp;&nbsp;- Posição atual<br>&nbsp;&nbsp;- Sentido do movimento (subindo/descendo)<br>&nbsp;&nbsp;- Status de funcionamento<br>&nbsp;&nbsp;- Indicadores de carga<br>4. Sistema atualiza informações em tempo real<br>5. Sistema registra ações de monitoramento em log |
| Fluxo Alternativo | 1. Visualização detalhada:<br>&nbsp;&nbsp;1.1. Usuário seleciona elevador específico<br>&nbsp;&nbsp;1.2. Sistema exibe informações detalhadas |
| Fluxo de Exceção | 1. Falha na comunicação com elevador:<br>&nbsp;&nbsp;1.1. Sistema indica elevador com status de erro<br>&nbsp;&nbsp;1.2. Sistema registra falha no log<br>&nbsp;&nbsp;1.3. Sistema tenta reconexão |

### <a name="uc-04"></a>UC-04: Configurar Zoneamento
| Aspecto | Descrição |
|---------|-----------|
| Função | Permitir a configuração de zoneamento dos elevadores em unidades com mais de 20 andares, definindo quais elevadores atendem determinados grupos de andares |
| Atores | - Administrador do Sistema |
| Pré-condições | - Administrador deve estar autenticado no sistema<br>- Unidade deve ter mais de 20 andares<br>- Sistema deve estar operacional |
| Pós-Condição | - Zoneamento dos elevadores configurado<br>- Ações registradas em logs auditáveis |
| Fluxo Principal | 1. Administrador acessa módulo de configuração de zoneamento<br>2. Sistema exibe configuração atual<br>3. Administrador seleciona grupo de andares<br>4. Administrador define elevadores para atendimento do grupo<br>5. Sistema valida configuração<br>6. Sistema registra configuração em log<br>7. Sistema ativa novo zoneamento |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | 1. Configuração inválida:<br>&nbsp;&nbsp;1.1. Sistema detecta inconsistência no zoneamento<br>&nbsp;&nbsp;1.2. Sistema exibe mensagem de erro<br>&nbsp;&nbsp;1.3. Sistema mantém configuração anterior |

### <a name="uc-05"></a>UC-05: Controlar Carga
| Aspecto | Descrição |
|---------|-----------|
| Função | Monitorar e controlar a capacidade de carga dos elevadores, emitindo avisos e parando a operação quando excedida a capacidade máxima |
| Atores | - Administrador do Sistema<br>- Operador |
| Pré-condições | - Sistema deve estar operacional<br>- Sensores de carga funcionando |
| Pós-Condição | - Status de carga monitorado<br>- Operação do elevador controlada conforme capacidade<br>- Ações registradas em logs auditáveis |
| Fluxo Principal | 1. Sistema monitora constantemente a carga do elevador<br>2. Sistema detecta peso atual<br>3. Sistema compara com a capacidade máxima<br>4. Se carga excedida:<br>&nbsp;&nbsp;- Sistema emite aviso<br>&nbsp;&nbsp;- Sistema para operação do elevador<br>5. Sistema aguarda regularização da carga<br>6. Sistema registra ocorrência em log |
| Fluxo Alternativo | 1. Aproximação do limite:<br>&nbsp;&nbsp;1.1. Sistema detecta 90% da capacidade<br>&nbsp;&nbsp;1.2. Sistema emite alerta preventivo |
| Fluxo de Exceção | 1. Falha no sensor de carga:<br>&nbsp;&nbsp;1.1. Sistema indica erro no sensor<br>&nbsp;&nbsp;1.2. Sistema para operação do elevador<br>&nbsp;&nbsp;1.3. Sistema notifica manutenção |

### <a name="uc-06"></a>UC-06: Gerenciar Emergências
| Aspecto | Descrição |
|---------|-----------|
| Função | Gerenciar o comportamento dos elevadores em situações de emergência, seja incêndio ou outras ocorrências |
| Atores | - Administrador do Sistema<br>- Operador |
| Pré-condições | - Sistema deve estar operacional<br>- Sensores de emergência ativos |
| Pós-Condição | - Protocolo de emergência executado<br>- Ações registradas em logs auditáveis |
| Fluxo Principal | 1. Sistema detecta situação de emergência<br>2. Sistema identifica tipo de emergência:<br>&nbsp;&nbsp;a) Se incêndio: direciona todos elevadores ao térreo e abre portas<br>&nbsp;&nbsp;b) Se outra emergência: direciona elevador ao andar mais próximo, abre portas, aguarda saída dos passageiros, fecha portas e mantém parado<br>3. Sistema registra ocorrência em log |
| Fluxo Alternativo | 1. Acionamento manual:<br>&nbsp;&nbsp;1.1. Operador aciona protocolo de emergência<br>&nbsp;&nbsp;1.2. Sistema solicita confirmação<br>&nbsp;&nbsp;1.3. Sistema executa protocolo selecionado |
| Fluxo de Exceção | 1. Falha na execução do protocolo:<br>&nbsp;&nbsp;1.1. Sistema tenta protocolo alternativo<br>&nbsp;&nbsp;1.2. Sistema notifica operadores<br>&nbsp;&nbsp;1.3. Sistema aciona alarme sonoro |

### <a name="uc-07"></a>UC-07: Chamar Elevador
| Aspecto | Descrição |
|---------|-----------|
| Função | Permitir que usuários solicitem o elevador através da botoeira externa, selecionando o andar desejado |
| Atores | - Passageiro |
| Pré-condições | - Sistema deve estar operacional<br>- Elevador em funcionamento normal |
| Pós-Condição | - Chamada registrada<br>- Elevador direcionado ao andar solicitado<br>- Ação registrada em logs auditáveis |
| Fluxo Principal | 1. Passageiro acessa botoeira externa<br>2. Sistema exibe opções de andares<br>3. Passageiro seleciona andar desejado<br>4. Sistema registra chamada<br>5. Sistema direciona elevador apropriado<br>6. Sistema registra ação em log |
| Fluxo Alternativo | 1. Seleção de múltiplos andares:<br>&nbsp;&nbsp;1.1. Passageiro seleciona mais de um andar<br>&nbsp;&nbsp;1.2. Sistema organiza paradas em sequência lógica |
| Fluxo de Exceção | 1. Elevador indisponível:<br>&nbsp;&nbsp;1.1. Sistema indica indisponibilidade<br>&nbsp;&nbsp;1.2. Sistema busca elevador alternativo<br>&nbsp;&nbsp;1.3. Sistema notifica sala de controle |

### <a name="uc-08"></a>UC-08: Acessar Andar VIP
| Aspecto | Descrição |
|---------|-----------|
| Função | Controlar acesso aos andares VIP através do reconhecimento facial pela câmera do elevador |
| Atores | - Passageiro |
| Pré-condições | - Sistema deve estar operacional<br>- Câmera de reconhecimento facial ativa<br>- Elevador em funcionamento normal |
| Pós-Condição | - Acesso permitido/negado ao andar VIP<br>- Ação registrada em logs auditáveis |
| Fluxo Principal | 1. Passageiro seleciona andar VIP<br>2. Sistema ativa câmera de reconhecimento facial<br>3. Sistema realiza reconhecimento facial<br>4. Sistema valida autorização<br>5. Sistema libera/nega acesso ao andar<br>6. Sistema registra ação em log |
| Fluxo Alternativo | 1. Autorização manual:<br>&nbsp;&nbsp;1.1. Sistema não consegue reconhecer face<br>&nbsp;&nbsp;1.2. Sistema solicita autorização da sala de controle |
| Fluxo de Exceção | 1. Falha no reconhecimento facial:<br>&nbsp;&nbsp;1.1. Sistema exibe mensagem de erro<br>&nbsp;&nbsp;1.2. Sistema permite nova tentativa<br>2. Câmera inoperante:<br>&nbsp;&nbsp;2.1. Sistema notifica falha<br>&nbsp;&nbsp;2.2. Sistema aciona suporte técnico |

### <a name="uc-09"></a>UC-09: Visualizar Status
| Aspecto | Descrição |
|---------|-----------|
| Função | Permitir a visualização do status dos elevadores através dos displays internos e externos |
| Atores | - Administrador do Sistema<br>- Operador<br>- Passageiro |
| Pré-condições | - Sistema deve estar operacional<br>- Displays funcionando |
| Pós-Condição | - Informações de status exibidas<br>- Ações registradas em logs auditáveis |
| Fluxo Principal | 1. Sistema exibe nos displays internos:<br>&nbsp;&nbsp;- Andar atual<br>&nbsp;&nbsp;- Andares de parada<br>2. Sistema exibe nos displays externos:<br>&nbsp;&nbsp;- Sentido do movimento (subindo/descendo)<br>&nbsp;&nbsp;- Andar atual<br>3. Sistema registra funcionamento em log |
| Fluxo Alternativo | 1. Exibição alternativa:<br>&nbsp;&nbsp;1.1. Em caso de manutenção programada<br>&nbsp;&nbsp;1.2. Sistema exibe mensagem informativa |
| Fluxo de Exceção | 1. Falha no display:<br>&nbsp;&nbsp;1.1. Sistema detecta falha<br>&nbsp;&nbsp;1.2. Sistema ativa display secundário<br>&nbsp;&nbsp;1.3. Sistema notifica manutenção |

### <a name="uc-10"></a>UC-10: Registrar Logs
| Aspecto | Descrição |
|---------|-----------|
| Função | Registrar todas as ações de comando de controle do sistema de elevadores em logs auditáveis |
| Atores | - Administrador do Sistema |
| Pré-condições | - Sistema deve estar operacional<br>- Sistema de armazenamento de logs ativo |
| Pós-Condição | - Ações registradas e armazenadas no sistema de logs |
| Fluxo Principal | 1. Sistema detecta ação de comando de controle<br>2. Sistema captura informações da ação:<br>&nbsp;&nbsp;- Data/hora<br>&nbsp;&nbsp;- Tipo de ação<br>&nbsp;&nbsp;- Usuário responsável<br>&nbsp;&nbsp;- Detalhes da operação<br>3. Sistema armazena log de forma auditável |
| Fluxo Alternativo | 1. Consulta de logs:<br>&nbsp;&nbsp;1.1. Administrador solicita visualização<br>&nbsp;&nbsp;1.2. Sistema exibe logs filtrados por período |
| Fluxo de Exceção | 1. Falha no armazenamento:<br>&nbsp;&nbsp;1.1. Sistema tenta armazenamento alternativo<br>&nbsp;&nbsp;1.2. Sistema notifica administrador<br>&nbsp;&nbsp;1.3. Sistema mantém em buffer temporário |


