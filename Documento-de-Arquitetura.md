### Histórico de Versão

| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 21/10/2015| 0.1| Criação do documento| João Guilherme|

## 1 Introdução

### 1.1 Escopo
   Este documento apresenta uma visão geral da arquitetura do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas e criar subsídio para o entendimento dessas decisões.

### 1.2 Escopo
   O sistema do projeto Quetzal compreende na criação de projetos e na criação de equipes e subequipes que prestarão serviços para a execução desses projetos. 

## 2 Representação da Arquitetura

![Arquitetura](https://github.com/ProjetoQuetzal/Docs-Imagens/blob/master/arquitetura.png)

## 3 Visão de Casos de Uso

### 3.1 Descrição resumida dos Casos de Uso:

#### Cadastrar Perfil
   O observador pode se cadastrar no sistema caso este ainda não possua login.

#### Visualizar Perfil
   O observador/membro/administrador pode visualizar seus dados na página de perfil.

#### Editar Perfil
   O observador/membro/administrador pode editar os dados do seu perfil.

#### Excluir Perfil
   O observador/membro/administrador pode excluir seu perfil caso não seja integrante de nenhuma equipe de projeto.

#### Visualizar Projeto
   O observador/membro/administrador pode visualizar os projetos que foram criados e estão em andamento.

#### Visualizar Equipe
   O observador/membro/administrador pode visualizar as equipes e subequipes presentes em cada projeto.

#### Propor projeto
   O observador/membro pode propor um projeto que será avalizado pelo administrador. Esta funcionalidade não se estenderá ao administrador, já que este pode criar um projeto diretamente.

#### Editar projeto proposto
   O observador/membro poderá editar o projeto proposto. O administrador também poderá editar um projeto proposto para que ele aceite o mesmo.

#### Visualizar projeto proposto
   O observador/membro poderá visualizar os projetos que foram propostos por ele.

#### Excluir projeto proposto
   O observador/membro poderá excluir um projeto que ele propôs desde que ele não esteja com o status aceito pelo administrador, caso esteja sido aceito ele já é um projeto de fato e somente o administrador poderá excluí-lo.

#### Entrar na equipe
   O observador/membro poderá entrar em uma equipe de projeto.

#### Solicitar sair de equipe
   O membro poderá solicitar ao administrador sua exclusão de uma equipe ou subequipe de projeto.

#### Arquivar projeto
   O administrador poderá arquivar um projeto.

#### Criar projeto
   O administrador poderá criar um projeto.

#### Editar projeto
   O administrador poderá editar um projeto.

#### Visualizar projeto
   O administrador poderá visualizar um projeto.

#### Excluir projeto
   O administrador poderá excluir um projeto.

#### Avaliar projeto proposto
   O administrador poderá avaliar um projeto que foi proposto por um membro/observador e decidir se aceita ou recusa o mesmo.

#### Criar equipe
   O administrador poderá criar uma equipe dentro de um projeto ou uma subequipe dentro de uma equipe.

#### Editar equipe
   O administrador poderá editar uma equipe dentro de um projeto ou uma subequipe dentro de uma equipe.

#### Avaliar solicitação de um membro
   O administrador poderá avaliar uma solicitação para sair de uma equipe que foi proposta por um membro e decidir se aceita ou recusa o mesma.

### 3.2 Realização dos Casos de Uso:

#### Excluir Perfil
   1. A requisição é feita para a aplicação;

   2. A requisição é roteada para a controller correspondente;

   3. A controller interage com a model para buscar os dados que necessita;

   4. A model busca os dados solicitados pela controller;

   5. A controller verifica se é possível realizar a exclusão do perfil e enviará para a view a resposta que deverá ser exibida ao usuário.
  
## 4 Visão Lógica

O sistema Quetzal será executado via web em browser, que por sua vez fará requisições ao sistema no servidor. Nessa sessão será explicada cada uma das camadas que estão  sendo executadas no servidor.

### 4.1 view

Esta é a primeira das camadas encontradas após ser feita uma requisição para o sistema. Consiste na conexão simples entre as páginas do browser e as classes ruby por trás do sistema. Essas classes são responsáveis por chamar as controllers para que estas realizem as ações.

### 4.2 controller

As classes do pacote controller são responsáveis por toda a lógica do sistema. Serão sempre instanciadas por uma view. Estas classes farão toda a manipulação dos dados, realizando a conexão entre a model, para obter todos os dados a serem trabalhados, e a view para apresentar os dados obtidos ao usuário.

### 4.3 model

As classes presentes no pacote model são as classes mais simples do sistema, porém de grande importância já que elas são responsáveis por ter as entidades representadas no sistema.
Estas classes serão instanciadas pelas classes no pacote controller.

## 5 Visão de dados

O pacote model, que fará toda conexão com o banco de dados irá obter dados dos usuários e das equipes. Com estes dados será possível a conclusão de todas as funcionalidades propostas pelo Quetzal.

### 5.1 Usuários

Seguem os dados dos uauários que serão armazenados no sistema:

####idUser:
O idUser será utilizado para armazenar o registro ID do usuário, para facilitar a procura pelo mesmo.
####name:
O campo name será utilizado para armazenar o nome completo do usuário.
####email:
O campo email será utilizado para armazenar o email do usuário.
####password:
O campo password será utilizado para armazenar a senha do usuário.

### 5.2 Membros

Seguem os dados dos membros das equipes que serão armazenados no sistema:
####idTeam:
O idTeam será utilizado para acessar o registro ID das equipes que o usuário partipa e trazer suas informações.
####idRole:
O idTeam será utilizado para armazenar o papel do membro dentro da equipe.


### 5.3 Equipes

Seguem os dados das equipes que serão armazenados no sistema:
####idTeam:
O idTeam será utilizado para armazenar o registro ID das equipes para facilitar o acesso a mesma.
####idFather:
Caso seja uma subequipe, o idFather será utilizado para acessar o ID da equipe que está acima dessa subequipe .

## 6 Qualidade

A arquitetura proposta neste documento impacta direto em vários quesitos de qualidade do software, como por exemplo extensibilidade, confiabilidade, e a capacidade de ser alterado, alterando um módulo sem comprometer os outros pacotes. A arquitetura do sistema garante melhor rendimento do mesmo, facilitando a resulução de bugs que são encontrados no sistema.