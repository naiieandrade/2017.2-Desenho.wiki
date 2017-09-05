# 1. MER (Modelo Entidade Relacionamento)


<p align="justify"> O banco de dados está na versão 2.0, sendo mostrada a versão 1.0 a seguir e a versão 2.0 na sequência: </p>

## 1.1 Versão Anterior do Banco de Dados (1.1)

<img src="https://github.com/naiieandrade/2017.2-Desenho/wiki/imgs/banco1versao.jpeg">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/naiieandrade/2017.2-Desenho/imgs/banco1versao.jpeg)

## 1.2 Versão Atual do Banco de Dados (2.0)

<img src="https://github.com/naiieandrade/2017.2-Desenho/wiki/imgs/desenhoConceitual.jpg">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/naiieandrade/2017.2-Desenho/imgs/desenhoConceitual.jpg)

## 2. Dicionário de Dados - DD

### 2.1.1 Entidade: Person

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|id_person|Numérico| | | atributo de identificação da pessoa|
|phone_person|Texto|14|(xx) 9xxxx-xxxx| número de telefone da pessoa|
|cpf|Texto|14|xxx.xxx.xxx-xx|cpf da pessoa|
|birth_date|Texto|5|dd/mm| data de aniversário|
|name_person|Texto|26| | nome da pessoa |

### 2.1.2 Entidade: Client

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|email_client|Texto|26|email@operadora.com| email para login no sistema |
|password_client|Texto|10| | senha para login no sistema |

### 2.1.3 Entidade: Employee

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|email_employee|Texto|26|email@operadora.com | email para login no sistema |
|password_employee|Texto|10| | senha para login no sistema|
|entry_time|Texto|5 |hh:mm |horário de entrada do funcionário no estabelecimento. |
|exit_time|Texto|5|hh:mm| horário de saída do funcionário do estabelecimento. |

### 2.1.4 Entidade: Owner

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|cnpj|Texto|18|xx.xxx.xxx/xxxx-xx| atributo de identificação do proprietário |

### 2.1.5 Entidade: Establishment

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|name_establishment||Texto|26| | nome do estabelecimento |
|ending_time|Texto|5|hh:mm| horário de fechamento do estabelecimento. |
|opening_time|Texto|5|hh:mm| horário de abertura do estabelecimento. |

### 2.1.6 Entidade: Schedule

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|hour|Texto|5|hh:mm| horário marcado. |
|date|Texto|10|hh:mm| data que será realizado o serviço.|

## 2.1.7 Entidade: Service

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|status|Texto|15 | | status do serviço, se ele está disponível ou não.|
