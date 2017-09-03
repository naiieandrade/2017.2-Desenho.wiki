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

|ID|Funcionalidades|
|--|--|
|F01| Cadastro de cliente |
|F02| Agendamento de serviço  |
|F03| Avaliação do estabelecimento |
|F04| Cadastro de estabelecimento |
|F05| Gerenciamento de agendamentos de serviço  |
|F06| Notificação de agendamento |


|FN|PR|NE|ID| Requisitos | 
|--|--|--|--|-------------|
|PR|NE|RF01| F. Cadastro de cliente. Incluir cadastro de Cliente  |
|PR|NE|RF02| Alterar cadastro de Cliente  |
|PR|NE|RF03| Excluir cadastro de Cliente  |
|PR|NE|RF04| F. Agendamento de serviço. Incluir cadastro de serviço agendado  |
|PR|NE|RF05| Consultar cadastro de serviço agendado  |
|PR|NE|RF06| Alterar cadastro de serviço agendado  |
|PR|NE|RF07| Excluir cadastro de serviço agendado  |
|PR|NE|RF08| Consultar histórico de serviços do cliente (?)  |
|PR|NE|RF09| Consultar serviço agendado por período de tempo (tipo, até o dia do agendamento?) |
|PR|NE|RF10| F. Avaliação do estabelecimento. Incluir avaliação do estabelecimento do qual o serviço foi prestado |
|PR|NE|RF11| Alterar avaliação do estabelecimento do qual o serviço foi prestado |
|PR|NE|RF12| Consultar avaliação média do estabelecimento |
|PR|NE|RF01| -- |
|PR|NE|RF13| F. Cadastro de estabelecimento. Incluir cadastro de estabelecimento  |
|PR|NE|RF14| Alterar cadastro de estabelecimento  |
|PR|NE|RF15| Excluir cadastro de estabelecimento  |
|PR|NE|RF16| F. Gerenciamento de agendamentos de serviço. Incluir cadastro de serviço  |
|PR|NE|RF17| Consultar cadastro de serviço agendado |
|PR|NE|RF18| Alterar cadastro de serviço agendado |
|PR|NE|RF19| Excluir cadastro de serviço agendado |
|PR|NE|RF20| Consultar dados de cliente com serviço agendado |
|PR|NE|RF21| Consultar histórico de serviços agendados |
|PR|NE|RF22| Consultar serviço agendado por período de tempo |


<table>
  <tr>
    <th>Funcionalidade</th>
    <th>PR</th>
    <th>NE</th>
    <th>ID</th>
    <th>Requisito</th>
  </tr>
  <tr>
    <td rowspan="3"><b>F01</b> - Cadastro de cliente</td>
    <td>PR01</td>
    <td>NE01</td>
    <td>RQ01</td>
    <td>Incluir cadastro de Cliente</td>
  </tr>
  <tr>
    <td>PR02</td>
    <td>NE02</td>
    <td>RQ02</td>
    <td> Alterar cadastro de Cliente</td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Excluir cadastro de Cliente <br></td>
  </tr>
<tr>
    <td rowspan="6"><b>F02</b> - Agendamento de serviço</td>
    <td>PR01</td>
    <td>NE01</td>
    <td>RQ01</td>
    <td>Incluir cadastro de serviço agendado</td>
  </tr>
  <tr>
    <td>PR02</td>
    <td>NE02</td>
    <td>RQ02</td>
    <td> Consultar cadastro de serviço agendado</td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Alterar cadastro de serviço agendado <br></td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Excluir cadastro de serviço agendado <br></td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Consultar histórico de serviços do cliente(?) <br></td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Consultar serviço agendado por período de tempo (tipo, até o dia do agendamento?)<br></td>
  </tr>
<tr>
    <td rowspan="3"><b>F03</b> - Avaliação do estabelecimento</td>
    <td>PR01</td>
    <td>NE01</td>
    <td>RQ01</td>
    <td>Incluir avaliação do estabelecimento do qual o serviço foi prestado</td>
  </tr>
  <tr>
    <td>PR02</td>
    <td>NE02</td>
    <td>RQ02</td>
    <td> Alterar avaliação do estabelecimento do qual o serviço foi prestado</td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Consultar avaliação média do estabelecimento <br></td>
  </tr>
<tr>
    <td rowspan="4"><b>F04</b> - Cadastro de estabelecimento</td>
    <td>PR01</td>
    <td>NE01</td>
    <td>RQ01</td>
    <td>Incluir cadastro de estabelecimento</td>
  </tr>
  <tr>
    <td>PR02</td>
    <td>NE02</td>
    <td>RQ02</td>
    <td>Alterar cadastro de estabelecimento</td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Consultar estabelecimento cadastrado <br></td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Excluir cadastro de estabelecimento <br></td>
  </tr>
<tr>
    <td rowspan="7"><b>F04</b> - Gerenciamento de agendamentos de serviço</td>
    <td>PR01</td>
    <td>NE01</td>
    <td>RQ01</td>
    <td>Incluir cadastro de serviço</td>
  </tr>
  <tr>
    <td>PR02</td>
    <td>NE02</td>
    <td>RQ02</td>
    <td>Consultar cadastro de serviço agendado</td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Alterar cadastro de serviço agendado <br></td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Excluir cadastro de serviço agendado <br></td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Consultar dados de cliente com serviço agendado <br></td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Consultar histórico de serviços agendados <br></td>
  </tr>
  <tr>
    <td>PR03</td>
    <td>NE03</td>
    <td>RQ03</td>
    <td>Consultar serviço agendado por período de tempo <br></td>
  </tr>

</table>


## Matriz de rastreabilidade