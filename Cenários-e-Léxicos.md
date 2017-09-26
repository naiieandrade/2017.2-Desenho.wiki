# 1. Introdução
Os cenários e léxicos tratam-se de uma linguagem de denotação para explicar termos de uma forma mais elegante, sobre os termos mais técnicos do sistema.

# 2. Cenários e Léxicos

## 2.1 Léxicos

| | Cliente | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ator que interage diretamente com o sistema na forma de consumidor, que  consome dos serviços prestados dentro pelos os estabelecimentos dentro do sistema.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>O cliente pode se cadastrar no sistema, além de poder alterar e até se excluir do sistema.</li><li> Responsável pelo consumo dos serviços prestados pelo estabelecimento.</li></ul>

| | Proprietário | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ator que interage diretamente com o sistema na forma de fornecedor, que disponibiliza serviços de seu estabelecimento pelo sistema.</li><li>Cria o estabelecimento e disponibiliza seus serviços para que os clientes possam marcar a realização de um serviço.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>O proprietário pode se cadastrar no sistema, além de poder alterar e até se excluir do sistema.</li><li>Responsável por disponibilizar os serviços prestados pelo estabelecimento.</li></ul>

| | Funcionário | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ator que interage diretamente com o sistema na forma de fornecedor, que presta os serviços disponibilizados no estabelecimento pelo proprietário.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>O funcionário pode se cadastrar no sistema, além de poder alterar e até se excluir do sistema.</li><li>Responsável por prestar os serviços disponibilizados pelo estabelecimento.</li></ul>

| | Estabelecimento | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>É uma organização composta por proprietário, funcionários, serviços e agendamentos.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>A existência de um estabelecimento cria uma lógica organizacional para a interação entre os atores</li></ul>

| | Manter Pessoa | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>É o ato de registrar, alterar e excluir os atores presentes no sistema.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Atinge diretamente os atores: Clientes,Proprietários e Funcionários.</li></ul>

| | Realizar Login | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Tarefa realizada por clientes,funcionários e proprietários, para acessar o sistema usufruir dos recursos internos.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Transmite confiabilidade aos atores em relação ao controle de acesso aos dados.</li></ul>
| <b><i>Precondição</i></b> | <ul><li>Os atores (clientes, funcionários e proprietários) devem estar previamente cadastrados no sistema antes de tentarem realizar o login.</li></ul>

| | Ler Notificações | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Tarefa realizada pelo cliente, quando este deseja ler as notificações que o sistema o manda sobre os serviços previamente marcados nos estabelecimentos.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>O cliente pode se cadastrar no sistema, além de poder alterar e até se excluir do sistema.</li><li> Responsável pelo consumo dos serviços prestados pelo estabelecimento.</li></ul>
| <b><i>Precondição</i></b> | <ul><li>O cliente deve estar previamente cadastrado e ter realizado login.</li></ul>

| | Comunicar Cliente | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ação realizada pelo sistema, quando este confirma o horário ou retira de seus serviço, previamente marcados nos estabelecimentos.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Fornece um feedback ao cliente em relação a confirmação do seu agendamento.</li></ul>

| | Realocar Agendamentos | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ação realizada pelo cliente, quando este deseja remarcar um horário que estava previamente agendado.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Ao realocar agendamento, o cliente necessita aguardar uma nova notificação para ter seu horário confirmado.</li></ul>

| | Confirmar Agendamento | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ação realizada em conjunto entre o cliente e o sistema.</li><li>O sistema envia uma notificação para o cliente sobre os serviços previamente marcados, e o cliente reafirma que comparecerá na data marcada.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Feedback para as duas partes em relação ao serviço agendado.</li></ul>
| <b><i>Precondição</i></b> | <ul><li>Um agendamento prévio deve ser realizado.</li></ul>

| | Buscar Serviços | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ação realizada pelo cliente, quando este deseja procurar os serviços disponibilizados nos estabelecimentos.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Facilita a filtragem de estabelecimentos que fornecem os serviços desejados pelo cliente.</li></ul>

| | Agendar Serviços | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ação realizada pelo cliente, quando este deseja marcar um horário disponível  por um determinado serviço dentro dos serviços disponíveis nos estabelecimentos.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Facilita ao cliente o acesso aos horários disponíveis e a marcação do serviço.</li></ul>

| | Manter Agendamentos | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>É um ato de registrar, alterar, excluir ou visualizar agendamentos de serviços.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Permite aos atores manter um controle dos seus agendamentos.</li><li>Necessita de serviços previamente registrados no sistema.</li></ul>

| | Avaliar Estabelecimentos | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ação realizada pelo cliente, quando este deseja classificar um estabelecimento em relação aos serviços prestados por ele.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Estabelecimentos bem avaliados contribuem na escolha dos clientes por serviços.</li></ul>

| | Consultar Disponibilidade do Serviço | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ação realizada pelo cliente, quando este deseja verificar se o serviço desejado está disponível ou não no estabelecimento em que o mesmo escolheu.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Retorna ao cliente um feedback em relação aos serviços disponíveis nos estabelecimento</li></ul>

| | Consultar Avaliação do Serviço | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ação realizada pelo cliente, quando este deseja visualizar a avaliação dele e de outros clientes em relação aos serviços prestados pelo estabelecimento.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>Avaliações de outros clientes influenciam na escolha de um estabelecimento</li></ul>

| | Manter Estabelecimento | 
|  :---: | :---: |
| <b><i>Noção</i></b> | <ul><li>Ação realizada pelo proprietário, quando este deseja registrar, alterar, excluir ou visualizar o estabelecimento no sistema.</li></ul>
| <b><i>Impacto</i></b> | <ul><li>A existência de um estabelecimento impacta na disponibilização de serviços e na interação entre cliente e prestadores de serviço.</li></ul>

## 2.2 Cenários

### 2.2.1 Cenário 01 

| | **Realizar Login** |
|  :---: | :---: |
| <b>Objetivo</b> | Efetuar cadastro |
| <b>Contexto</b> | O usuário, via web, irá tentar se cadastrar na aplicação |
| <b>Atores</b> | Cliente, Proprietário, Funcionário |
| <b>Recursos</b> | <ul><li> Acesso à internet </li></ul>|
| <b>Episódios</b> | <ul><li> O usuário preencherá os campos necessários </li></ul>
<ul><li> O sistema pode retornar erro, caso não esteja conectado à internet </li></ul>
<ul><li> O sistema informará o usuário caso algum dado seja inválido </li></ul> 
<ul><li> O cadastro será finalizado e salvo no banco de dados </li></ul> |

### 2.2.2 Cenário 02 
| | **Ler Notificações** |
|  :---: | :---: |
| <b>Objetivo</b> | O Cliente deve ler suas possíveis notificações |
| <b>Contexto</b> | Caso haja alguma alteração em algum agendamento o cliente deve ser notificado |
| <b>Atores</b> | Cliente |
| <b>Recursos</b> | <ul><li> Acesso à internet </li></ul>|
| <b>Exceção</b> |  |
| <b>Episódios</b> | <ul><li> O cliente acessa a área de notificações </li></ul>
<ul><li> Ao clicar em uma notificação, o usuário poderá ver todas as informaçoes sobre alguma alteração de agendamento </li></ul> |

### 2.2.3 Cenário 03 
| | **Comunicar Cliente** |
|  :---: | :---: |
| <b>Objetivo</b> | O Cliente deve ser comunicado sobre alterações |
| <b>Contexto</b> | Caso haja alguma alteração em algum agendamento o cliente deve ser notificado |
| <b>Atores</b> | Funcionário, Proprietário, Cliente |
| <b>Recursos</b> | <ul><li> Acesso à internet </li></ul>|
| <b>Exceção</b> |  |
| <b>Episódios</b> | <ul><li> Após uma atualização de agendamento, o funcionário ou proprietário devem escrever uma mensagem com as informações sobre a atualização </li></ul>
<ul><li> O funcionário ou proprietário devem confirmar ou rejeitar agendamentos realizados por clientes, após isso o cliente será comunicado com o resultado</li></ul> |

