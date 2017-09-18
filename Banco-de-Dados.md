# 1. MER (Modelo Entidade Relacionamento)

<p align="justify"> O banco de dados está na versão 3.0, sendo mostrada a versão 1.0 a seguir, a versão 2.0 na sequência e por fim a terceira e atual versão do banco de dados, a versão 3.0: </p>

## 1.1 Primeira Versão do Banco de Dados (1.0)

<img src="https://github.com/naiieandrade/2017.2-Desenho/wiki/imgs/banco1versao.jpeg">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/naiieandrade/2017.2-Desenho/imgs/banco1versao.jpeg)

## 1.2 Segunda Versão do Banco de Dados (2.0)

<img src="https://github.com/naiieandrade/2017.2-Desenho/wiki/imgs/desenhoConceitual.jpg">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/naiieandrade/2017.2-Desenho/imgs/desenhoConceitual.jpg)

## 1.3 Terceira Versão (atual) do Banco de Dados (3.0)

<img src="https://github.com/naiieandrade/2017.2-Desenho/wiki/imgs/desenhoConceitual3.0.jpg">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/naiieandrade/2017.2-Desenho/imgs/desenhoConceitual3.0.jpg)

## 1.4 Dicionário de Dados - DD

### 1.4.1 Entidade: Person

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|phonePerson|Texto|14|(xx) 9xxxx-xxxx| número de telefone da pessoa|
|cpf|Texto|14|xxx.xxx.xxx-xx|cpf da pessoa|
|birthDate|Texto|5|dd/mm| data de aniversário|
|namePerson|Texto|26| | nome da pessoa |

### 1.4.2 Entidade: Client

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|idClient|Numérico| | | atributo de identificação do cliente|
|emailClient|Texto|26|email@operadora.com| email para login no sistema |
|passwordClient|Texto|10| | senha para login no sistema |

### 1.4.3 Entidade: Employee

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|idEmployee|Numérico| | | atributo de identificação da pessoa|
|emailEmployee|Texto|26|email@operadora.com | email para login no sistema |
|passwordEmployee|Texto|10| | senha para login no sistema|
|entryTime|Texto|5 |hh:mm |horário de entrada do funcionário no estabelecimento. |
|exitTime|Texto|5|hh:mm| horário de saída do funcionário do estabelecimento. |

### 1.4.4 Entidade: Owner

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|cnpj|Texto|18|xx.xxx.xxx/xxxx-xx| atributo de identificação do proprietário |

### 1.4.5 Entidade: Establishment

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|nameEstablishment||Texto|26| | nome do estabelecimento |
|endingTime|Texto|5|hh:mm| horário de fechamento do estabelecimento. |
|openingTime|Texto|5|hh:mm| horário de abertura do estabelecimento. |

### 1.4.6 Entidade: Schedule

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|hour|Texto|5|hh:mm| horário marcado. |
|date|Texto|10|hh:mm| data que será realizado o serviço.|

### 1.4.7 Entidade: Service

| <b>Atributo</b> |  <b>Domínio</b>  |   <b>Tamanho</b>  | <b>Formato</b> | <b>Descrição</b> |  
|:---:|:---:|:---:|:---:|:---:|
|status|Texto|15 | | status do serviço, se ele está disponível ou não.|
