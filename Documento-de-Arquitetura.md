# 1. Traduções

## 1.1 Entidades

| **Inglês** | Português |
| :--- | :--- |
| <b><i>Person</i></b> | Pessoa |
| <b><i>Clien</i></b> | Cliente |
| <b><i>Employee</i></b> | Funcionário |
| <b><i>Owner</i></b> | Proprietário |
| <b><i>Establishment</i></b> | Estabelecimento |
| <b><i>Schedule</i></b> | Agenda |
| <b><i>EmployeePoints</i></b> | Ponto dos Funcionários |
| <b><i>Service</i></b> | Serviço |

## 1.2 Ligações entre entidades

| **Inglês** | Português |
| :--- | :--- |
| <b><i>work</i></b> | Trabalha |
| <b><i>register</i></b> | <ul><li>Registra</li><li>Cadastra</li></ul>
| <b><i>has</i></b> | <ul><li>Tem</li><li>Possui</li></ul>
| <b><i>contains</i></b> | Contém
| <b><i>do</i></b> | Faz
| <b><i>realize</i></b> | Realiza

# 2. Introdução

## 2.1 Finalidade

<p align="justify"> Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto MINUTA, desenvolvido na disciplina de Desenho de Software, que possui como clientes os pequenos empreendedores.</p>

## 2.2 Escopo

<p align="justify"> Este artefato documenta a arquitetura a ser implementada no software e abrange assuntos relacionados à metas e restrições arquiteturais, visões de casos de uso, processos, implementação, dados e lógica.</p>

## 2.3 Visão Geral

<p align="justify"> Este documento descreve os detalhes sobre as características arquiteturais do software MINUTA a ser desenvolvido, especificando os problemas relacionados a arquitetura da solução em software. O documento é dividido da seguinte maneira: inicialmente é apresentada a arquitetura da solução, em seguida as metas e restrições desta arquitetura são descritas, depois são apresentadas diversas visões sobre elementos da arquitetura e por fim todos os recursos referentes ao tamanho, desempenho e qualidade do software. Durante o documento serão apresentados os diagramas de casos de uso, pacotes, classes e a representação diagramada da modelagem do banco de dados.</p>

# 3. Representação da Arquitetura

<p align="justify"> O projeto MINUTA utilizará a arquitetura MTV (model-template-view), que é o padrão utilizado na linguagem Python com o framework Django e que organiza o sistema em três partes distintas: modelo, template e view.</p>

<p align="justify"> A camada de modelo é o lugar onde os dados são estruturados, consultados e validados. Ela se conecta diretamente com a camada de controle (view) pois a camada de controle que, através do input da camada de visão (template), irá definir quais dados serão consultados para que a camada de modelo faça conexão com a base de dados, e retorne sua resposta baseando-se nos dados analisados ou alterados. Um exemplo de classe da camada de modelo é a verificação de login, pois é uma ação requisitada por um ator que passa pela camada de visão, controle e, por fim, chega na camada de modelo para ser validada ou não.</p>

<p align="justify"> A camada de visão (template) é a responsável por todas as interações com o usuário e também fará contato com a camada de controle para definir quais informações serão mostradas para o usuário. As principais funções da camada de visão são mostrar a interface gráfica para os usuários e fazer a comunicação com a camada de controle. Um exemplo dessa camada é a interface do usuário na aplicação.</p>

<p align="justify"> A camada de controle (view) é a camada que faz a ligação entre usuário e os dados, tendo vital importância dentro da arquitetura de nosso sistema. Os principais métodos que serão implementados estão na camada de controle. Para que essa camada execute os métodos ela recebe os comandos passados pelo usuário através da camada de visão e manipula os dados recebidos da camada de modelo.
</p>

<p align="justify"> Esse modelo pode ser visto na figura abaixo.</p>

<img src="https://github.com/naiieandrade/2017.2-Desenho/wiki/imgs/mtv.png">


<p align="justify"> O MTV em Django segue o mesmo padrão da arquitetura MVC que outras linguagens utilizam, só se difere na questão de nomenclatura. A model tanto no MTV quanto no MVC mantém a relação entre os objetos e o banco de dados. A model é utilizada para trabalhar tanto com o banco de dados quanto com a view. O framework Django em sua versão <i>1.11.4</i>  disponibiliza uma biblioteca Models, que ajuda a se trabalhar com o banco de dados de maneira mais rápida. </p>

<p align="justify"> O template e a view do MTV e MVC respectivamente, possuem as mesmas funções de oferecer uma interface gráfica para o usuário além de ser a representação dos dados em formato específico, gerada a partir da controller.</p>

<p align="justify"> A Controller é utilizada para que seja possível realizar a conexão entre a tela onde o usuário consegue interagir com o software e os dados armazenados do programa, de modo que são realizadas ações relacionadas à manipulação desses dados do banco, como: listar, procurar, alterar, inserir ou deletar informações. Para realizar essas funções os views do Django recebem as requisições HTTP do browser direcionando para aos templates específicos, e, assim, executando os métodos solicitados. </p>

# 4. Metas e Restrições da Arquitetura

<p align="justify"> O sistema a ser desenvolvido será suportado por navegadores web como <i>Mozilla Firefox</i>, <i>Microsoft Edge</i> e <i>Google Chrome</i>, sendo otimizado para este último por conta de possuir recursos, em sua maioria, superiores aos outros navegadores disponíveis no mercado, além de abranger a maior parte dos usuários de navegadores mobile e desktop.</p>

<p align="justify"> O projeto será implementado usando a linguagem de programação <i>Python</i>, em sua terceira versão (Python3), no <i>framework</i> de desenvolvimento Django na versão <i>1.11.4</i> e terá comportamento responsivo, ou seja, o mesmo site da aplicação será otimizado para uso tanto em dispositivos móveis, quanto desktops, utilizando o framework de desenvolvimento <i>front-end Bootstrap 3</i>.</p>

<p align="justify"> Para que o software funcione será necessária conexão com a internet.</p>

<p align="justify"> O <i>software</i> por possuir uma base de dados pessoais bastante pertinente dos clientes, donos e funcionários dos estabelecimentos, deverá manter estes dados em segurança dentro da base de dados do sistema, assim como as credenciais de usuários se tornam necessárias para a filtragem de recursos dentro do <i>software</i>.</p>

# 5. Visão dos Casos de Uso

<img src="https://github.com/naiieandrade/2017.2-Desenho/wiki/imgs/diagramaDeCasosDeUso.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/naiieandrade/2017.2-Desenho/imgs/diagramaDeCasosDeUso.png)