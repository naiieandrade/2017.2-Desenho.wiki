## 2. Abreviações

PR - Problema

NE - Necessidade

RF - Requisito Funcional

UC - Casos de Uso

## 3. Definição do Problema

|ID|O Problema|Afeta|Cujo Impacto|Uma boa Solução seria|
|-------------|----------|-----|------------|---------------------|
|PR01| O problema de encontrar serviços que atendam as suas necessidades | As pessoas que precisam de tais serviços |  |Uma boa solução seria o desenvolvimento de um software que auxilie as pessoas interessadas em encontrar e agendar determinados serviços |
|PR02| O problema de divulgar e organizar o atendimento dos serviços prestados|As pessoas que prestam tais serviços ||Uma boa solução seria o desenvolvimento de um software que auxilie o estabelecimento e profissionais a organizar e gerenciar serviços agendados online|

## 4. Identificar Necessidades

|ID| Necessidade | Solução Atual| Solução Proposta |
|--|-------------|--------------|------------------|
|NE01| Poder marcar com antecedência serviços| Ir pessoalmente ao estabelecimento para marcar, por ligação ou mensagem| Um sistema da qual possa escolher o horário e data disponível para tal serviço |
|NE02| Ter a opção de escolher o profissional de sua preferência | Ir ao local para marcar e escolher ou marcar diretamente com o profissional | Um sistema do qual seja possível escolher o profissional de sua preferência e tenha acesso a sua disponibilidade de agenda |
|NE03| Ter a opção de ver a classificação do estabelecimento desejado | - | - |
|NE04| Ter a opção de buscar por serviços e/ou estabelecimentos específicos | - | - |
|NE05| Controlar estabelecimento | Horários são anotados em cadernos, agendas ou anotadas em celulares para organizar os horários dos clientes| Gerenciar todos os clientes e os serviços de suas preferências |
|NE06| Gerenciar serviços marcados | Geralmente é enviado uma mensagem um dia antes ou ligam para confirmar o horário do cliente | - |

## 5. Requisitos Funcionais

|PR|NE|ID| Requisitos | 
|--|--|--|-------------|
|PR|NE|RF01| F. Cadastro de cliente. Incluir cadastro de Cliente  |
|PR|NE|RF01| Alterar cadastro de Cliente  |
|PR|NE|RF01| Excluir cadastro de Cliente  |
|PR|NE|RF01| F. Agendamento de serviço. Incluir cadastro de serviço agendado  |
|PR|NE|RF01| Consultar cadastro de serviço agendado  |
|PR|NE|RF01| Alterar cadastro de serviço agendado  |
|PR|NE|RF01| Excluir cadastro de serviço agendado  |
|PR|NE|RF01| Consultar histórico de serviços do cliente (?)  |
|PR|NE|RF01| Consultar serviço agendado por período de tempo (tipo, até o dia do agendamento?) |
|PR|NE|RF01| F. Avaliação do estabelecimento. Incluir avaliação do estabelecimento do qual o serviço foi prestado |
|PR|NE|RF01| Alterar avaliação do estabelecimento do qual o serviço foi prestado |
|PR|NE|RF01| Consultar avaliação média do estabelecimento |
|PR|NE|RF01| -- |
|PR|NE|RF01| F. Cadastro de estabelecimento. Incluir cadastro de estabelecimento  |
|PR|NE|RF01| Alterar cadastro de estabelecimento  |
|PR|NE|RF01| Excluir cadastro de estabelecimento  |
|PR|NE|RF01| F. Gerenciamento de agendamentos de serviço. Incluir cadastro de serviço  |
|PR|NE|RF01| Consultar cadastro de serviço agendado |
|PR|NE|RF01| Alterar cadastro de serviço agendado |
|PR|NE|RF01| Excluir cadastro de serviço agendado |
|PR|NE|RF01| Consultar dados de cliente com serviço agendado |
|PR|NE|RF01| Consultar histórico de serviços agendados |
|PR|NE|RF01| Consultar serviço agendado por período de tempo |

|PR|NE|ID| Requisitos | 
|--|--|--|-------------|
|PR|NE|RF01| Consultar avaliação média do estabelecimento |
|PR|NE|RF01| ~~~~~~~~~~~~~~~~~~~~ |
|PR|NE|RF01| F. Cadastro de cliente. Criar login de Cliente  |
|PR|NE|RF01| O sistema deve permitir com que o Cliente possa procurar por serviços |
|PR|NE|RF01| O sistema deve permitir o Cliente manter cadastro no sistema |
|PR|NE|RF01| O sistema deve permitir o Cliente agendar tal serviço em horário disponível |
|PR|NE|RF01| O sistema deve permitir o Cliente escolher o profissional para o serviço desejado |
|PR|NE|RF01| O sistema deve permitir o Cliente classificar o estabelecimento que realizou serviço |
|PR|NE|RF01|--|
|PR|NE|RF01| O sistema deve permitir o Proprietário manter o cadastro do estabelecimento |
|PR|NE|RF01| O sistema deve permitir o Proprietário manter o cadastro dos profissionais do estabelecimento |
|PR|NE|RF01| O sistema deve permitir o Proprietário gerenciar a disponibilidade de horários do estabelecimento |
|PR|NE|RF01| O sistema deve permitir o Proprietário gerenciar informações sobre o estabelecimento |
|PR|NE|RF01| O sistema deve permitir o Proprietário visualizar dados dos clientes marcados |



## 7. Necessidades X Requisitos do Sistema

|        |RF01|RF02|RF03|RF04|RF05|RF06|RF07|RF08|RF09|RF10|RF11|RF12|RF13|RF14|RF15|RF16|RF17
|--------|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|---|
|**NE01**|    |    |    |    |    |    |    |    |    |    |    |  X |    |    |    |    |   |
|**NE02**|  X |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |   |
|**NE03**|    |    |    |    |    |    |    |    |    |    | X  |    |    |    |    |    |   |
|**NE04**|    |    |    |  X | X  |    |    |    |    |    |    |    |    |    |    |    |   |
|**NE05**|    |    | X  |    |    |    |    |    |    |    |    |    |    |    |    |    |   |
|**NE06**|    |    |    |    |    |  X |  X |  X |    |    |    |    | X  |    |    |    |   |
|**NE07**|    |    |    |    |    |    |    |    |    |    |  X |    |    | X  | X  |  X |   |
|**NE08**|    |    |    |    |    |    |    |    |    | X  |    |    |    |    |    |    |   |
|**NE09**|  X |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |   |
|**NE10**|    | X  |    |    |    |    |    |    |    |    |    |    |    |    |    |    |   |
|**NE11**|    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    | X |

## 8. Requisitos do Sistema X Casos de Uso

|        |UC01|UC02|UC03|UC04|UC05|UC06|UC07|UC08|UC09|UC10|UC11|UC12|UC13|UC14|
|--------|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
|**RF01**|  X |    |    |    |    |    |    |    |    |    |    |    |    |    |
|**RF02**|    | X  |    |    |    |    |    |    |    |    |    |    |    |    |
|**RF03**|    |    |  X |    |    |    |    |    |    |    |    |    |    |    |
|**RF04**|    |    |    |    |  X |  X | X  |    |    |    |    |    |  X |    |
|**RF05**|    |    |    |    |  X |  X | X  |    |    |    |    |    |    |    |
|**RF06**|    |    |    |    |    |    |    | X  |    |    |    |    |    |    |
|**RF07**|    |    |    |    |    |    |    | X  |    |    |    |    |    |    |
|**RF08**|    |    |    |    |    |    |    | X  |    |    |    |    |    |    |
|**RF09**|    |    |    |    |    |    |    |    |    |    |    |    |    |    |
|**RF10**|    |    |    |    |    |    |    |    |    |    |    |    |    |    |
|**RF11**|    |    |    |    |    |    |    |    | X  |    |    |    |    |    |
|**RF12**|    |    |    |    |    |    |    |    |    |    |    |    |    |  X |
|**RF13**|    |    |    |    |    |    |    | X  |    |    |    |    |    |    |
|**RF14**|    |    |    |    |    |    |    |    |  X | X  | X  | X  |    |    |
|**RF15**|    |    |    |    |    |    |    |    |  X | X  | X  | X  |    |    |
|**RF16**|    |    |    |    |    |    |    |    |  X | X  | X  | X  |    |    |
|**RF17**|    |    |    |  X |    |    |    |    |    |    |    |    |    |    |