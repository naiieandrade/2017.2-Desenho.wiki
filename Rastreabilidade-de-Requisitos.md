## 1. Abreviações

PR - Problema

NE - Necessidade

RF - Requisito Funcional

F - Funcionalidade


## 2. Definição do Problema

|ID|O Problema|Afeta|Cujo Impacto|Uma boa Solução seria|
|-------------|----------|-----|------------|---------------------|
|PR01| O problema de encontrar serviços que atendam as suas necessidades | As pessoas que precisam de tais serviços | A ineficácia de uma busca por um estabelecimento ou serviço que atenda as necessidades |Uma boa solução seria o desenvolvimento de um software que auxilie as pessoas interessadas em encontrar e agendar determinados serviços |
|PR02| O problema de divulgar e organizar o atendimento dos serviços prestados|As pessoas que prestam tais serviços | Falta de gerenciamento e controle da agenda dos serviços |Uma boa solução seria o desenvolvimento de um software que auxilie o estabelecimento e profissionais a organizar e gerenciar serviços agendados online|

## 3. Identificar Necessidades

|ID| Necessidade | Solução Atual| Solução Proposta |
|--|-------------|--------------|------------------|
|NE01| Poder marcar com antecedência serviços| Ir pessoalmente ao estabelecimento para marcar, por ligação ou mensagem| Um sistema da qual possa escolher o horário e data disponível para tal serviço |
|NE02| Ter a opção de buscar por serviços personalizados e/ou estabelecimentos específicos | Pesquisa de estabelecimentos entre conhecidos e por recomendação ou pesquisa na internet | Poder ver a avaliação de estabelecimentos e seus respectivos serviços disponíveis |
|NE03| Ter a opção de escolher o profissional de sua preferência | Ir ao local para marcar e escolher ou marcar diretamente com o profissional | Um sistema do qual seja possível escolher o profissional de sua preferência e tenha acesso a sua disponibilidade de agenda |
|NE04|  Gerenciar serviços marcados| Horários são anotados em cadernos, agendas ou anotadas em celulares para organizar e confirmar os horários dos clientes | Gerenciar todos os clientes e os serviços de suas preferências |


## 4. Requisitos Funcionais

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
    <td rowspan="3">PR01</td>
    <td rowspan="3">NE01</td>
    <td>RF01</td>
    <td>Incluir cadastro de Cliente</td>
  </tr>
  <tr>
    <td>RF02</td>
    <td> Alterar cadastro de Cliente</td>
  </tr>
  <tr>
    <td>RF03</td>
    <td>Excluir cadastro de Cliente <br></td>
  </tr>
<tr>
    <td rowspan="7"><b>F02</b> - Agendamento de serviço</td>
    <td rowspan="7">PR01</td>
    <td rowspan="6">NE01</td>
    <td>RF04</td>
    <td>Incluir cadastro de serviço agendado</td>
  </tr>
  <tr>
    <td>RF05</td>
    <td> Consultar cadastro de serviço agendado</td>
  </tr>
  <tr>
    <td>RF06</td>
    <td>Alterar cadastro de serviço agendado <br></td>
  </tr>
  <tr>
    <td>RF07</td>
    <td>Excluir cadastro de serviço agendado <br></td>
  </tr>
  <tr>
    <td>RF08</td>
    <td>Consultar serviço em aberto até a data agendada <br></td>
  </tr>
  <tr>
    <td>RF09</td>
    <td>Consultar histórico de serviços do cliente <br></td>
  </tr>
  <tr>
    <td>NE03</td>
    <td>RF10</td>
    <td>Escolher profissional para determinado serviço <br></td>
  </tr>
<tr>
    <td rowspan="3"><b>F03</b> - Avaliação do estabelecimento</td>
    <td rowspan="3">PR02</td>
    <td rowspan="3">NE02</td>
    <td>RF11</td>
    <td>Incluir avaliação do estabelecimento do qual o serviço foi prestado</td>
  </tr>
  <tr>
    <td>RF12</td>
    <td> Alterar avaliação do estabelecimento do qual o serviço foi prestado</td>
  </tr>
  <tr>
    <td>RF13</td>
    <td>Consultar avaliação média do estabelecimento <br></td>
  </tr>
<tr>
    <td rowspan="4"><b>F04</b> - Cadastro de estabelecimento</td>
    <td rowspan="4">PR02</td>
    <td rowspan="3">NE04</td>
    <td>RF14</td>
    <td>Incluir cadastro de estabelecimento</td>
  </tr>
  <tr>
    <td>RF15</td>
    <td>Alterar cadastro de estabelecimento</td>
  </tr>
  <tr>
    <td>RF16</td>
    <td>Excluir cadastro de estabelecimento <br></td>
  </tr>
  <tr>
    <td>NE02</td>
    <td>RF17</td>
    <td>Consultar estabelecimento cadastrado <br></td>
  </tr>
<tr>
    <td rowspan="4"><b>F05</b> - Cadastro de profissional</td>
    <td rowspan="4">PR02</td>
    <td rowspan="3">NE04</td>
    <td>RF18</td>
    <td>Incluir cadastro de profissional</td>
  </tr>
  <tr>
    <td>RF19</td>
    <td>Alterar cadastro de profissional</td>
  </tr>
  <tr>
    <td>RF20</td>
    <td>Excluir cadastro de profissional<br></td>
  </tr>
  <tr>
    <td>NE03</td>
    <td>RF21</td>
    <td>Consultar profissional cadastrado <br></td>
  </tr>
<tr>
    <td rowspan="8"><b>F06</b> - Gerenciamento de agendamentos de serviço</td>
    <td rowspan="8">PR02</td>
    <td rowspan="8">NE04</td>
    <td>RF22</td>
    <td>Incluir cadastro de serviço</td>
  </tr>
  <tr>
    <td>RF23</td>
    <td>Consultar cadastro de serviço agendado</td>
  </tr>
  <tr>
    <td>RF24</td>
    <td>Alterar cadastro de serviço agendado <br></td>
  </tr>
  <tr>
    <td>RF25</td>
    <td>Excluir cadastro de serviço agendado <br></td>
  </tr>
  <tr>
    <td>RF26</td>
    <td>Consultar dados de cliente com serviço agendado <br></td>
  </tr>
  <tr>
    <td>RF27</td>
    <td>Consultar histórico de serviços agendados <br></td>
  </tr>
  <tr>
    <td>RF28</td>
    <td>Consultar serviço agendado por período de tempo <br></td>
  </tr>
  <tr>
    <td>RF29</td>
    <td>Notificar cliente com confirmação de agendamento <br></td>
  </tr>
</table>


## 5. Matriz de rastreabilidade

![Modelagem](https://raw.githubusercontent.com/wiki/naiieandrade/2017.2-Desenho/imgs/RasteMod.png)
[Clique aqui para visualizar a imagem maior](https://raw.githubusercontent.com/wiki/naiieandrade/2017.2-Desenho/imgs/RasteMod.png)