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
   O observador/membro poderá excluir um projeto que ele propôs desde que ele não esteja sido aceito pelo administrador, caso esteja sido aceito somente o administrador poderá excluí-lo.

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

#### Criar equipe
   O administrador poderá editar uma equipe dentro de um projeto ou uma subequipe dentro de uma equipe.

#### Avaliar solicitação de um membro
   O administrador poderá avaliar uma solicitação para sair de uma equipe que foi proposta por um membro e decidir se aceita ou recusa o mesma.


  