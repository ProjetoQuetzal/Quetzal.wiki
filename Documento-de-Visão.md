
### Histórico de Versão

| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 11/09/2015| 0.1| Criação do Documento| Paulo Markes|
| 13/09/2015| 0.2| Criação do esqueleto do documento| Paulo Markes|
| 13/09/2015| 1.0| Elaboração do documento| Paulo Markes|
| 24/09/2015| 1.1| Alteração no Quadro de descrição dos _stakeholders_| Paulo Markes|
| 30/09/2015| 1.2| Atualização dos usuários do sistema| Paulo Markes|
| 30/09/2015| 2.0| Atualização das características e requisitos do sistema| Paulo Markes| 
Tabela 1 - Histórico de Versão

***
## 1 - Introdução

Esse documento tem por objetivo apresentar o contexto de forma mais detalhada, abordando pontos mais específicos do projeto em questão. Entre esses pontos, estão as necessidades, características e requisitos funcionais do projeto, além de apresentar a descrição de todos os envolvidos com o projeto suas principais necessidades.

## 2 - Estabelecimento do Produto

Esse tópico apresentará de forma detalhada o problema que o projeto irá atacar, bem como o diagrama de causas-efeitos e a sentença de posição do produto. A principal função dessa seção é explicar a existencia do projeto.

### 2.1 - Descrição do problema

Para descrição do problema foi utilizada uma tabela padrão de descrição de problemas para apresentar de forma mais intuitiva, objetiva e organizada o problema por trás do projeto.

<table>
  <tr>
    <td>O problema:</td>
    <td>Dificuldade na gestão de pessoas, equipes e projetos por parte da InSoft.</td>
  </tr>
  <tr>
    <td>Afeta:</td>
    <td>Gerentes de projetos e afeta ainda as Diretorias de: Projetos, de Desenvolvimento e de Gestão de Pessoas.</td>
  </tr>
  <tr>
    <td>Cujo impacto é:</td>
    <td> Dificuldade na formação de equipes para projetos, dificuldade na análise do desempenho de cada membro e dificuldade de alinhamento entre as diretorias mencionadas.</td>
  </tr>
  <tr>
    <td>Uma solução bem sucedida seria:</td>
    <td>Um sistema que permita controlar os dados dos membros, a adição desses membros em projetos, o controle das equipes que estão envolvidas com projetos e permita ainda a gerência das atividades realizadas pelos membros para poder atribuir pontuações á eles que auxiliarão na análise do desempenho de todos os membros da empresa.</td>
  </tr>
</table>
Tabela 2 - Framework de descrição de problemas

### 2.2 - Diagrama de causa-efeito

O diagrama de causa-efeito, também conhecido como _fishbone_, apresenta as causas principais que levam ao problema. A figura abaixo apresenta as causas e o problema principal que levam ao ProjetoQuetzal.
![Fishbone] (https://github.com/ProjetoQuetzal/Docs-Imagens/blob/master/fishbone%20-%20Fishbone%20Diagram.png?raw=true)
Figura 1 - Fishbone. Fonte: autor
### 2.3 - Sentença de posição do produto

Nesse item é apresentado o objetivo principal e a importância do projeto para os seus usuários, bem como uma comparação com uma outra ferramenta que pode ser uma concorrente em alguns dos aspectos abordados pelo sistema aqui proposto.

<table>
  <tr>
    <td>Para</td>
    <td> Membros da InSoft</td>
  </tr>
  <tr>
    <td> Que</td>
    <td> Desejam se informar sobre os projetos em que estão envolvidos e precisam ser gerenciados </td>
  </tr>
  <tr>
    <td> O (nome do produto) </td>
    <td> Projeto Quetzal</td>
  </tr>
  <tr>
    <td> Que </td>
    <td> Auxilia no controle das equipes e dos membros individualmente </td>
  </tr>
  <tr>
    <td> Ao contrário do </td>
    <td> Trello </td>
  </tr>
  <tr>
    <td> O nosso produto </td>
    <td> Gerencia não apenas os projetos e equipes, mas também os membros e seu desempenho na empresa </td>
  </tr>
</table>
Tabela 3 - Sentença de Posição do Produto

## 3 - Descrição dos Envolvidos e Usuários

Essa seção apresenta quem são os _stakeholders_ do projeto, os tipos de usuários e as características e necessidades de ambos.

### 3.1 - Descrição dos _Stakeholders_

Esse tópico apresenta uma tabela com a descrição de todos os _stakeholders_, isso é, todos os envolvidos no projeto, mas não são necessariamente usuários finais. 

| Responsabilidades| Descrição| Nome|
|:-------:|:----------------:|:------------------------------------------:|
| Desenvolvedor | Quem irá desenvolver e testar o sistema proposto de acordo com as regras pré definidas | Bruno Amorim, Bruno Contessotto, João Guilherme, Paulo Markes | 
| Gerente de projeto | Responsável por gerenciar a equipe, analisa a qualidade dos artefatos elaborados e realiza a integração entre todos os _stakeholders_ | Paulo Markes | 
| Desenvolvedor de _Gamification_ | Responsável por aplicar a gamificação no Gerenciamento de Pesssoas dentro da empresa | Bruno Contessotto, Fillipe Glauco, Iago Mendes, Lucas Rufino, Paulo Markes |
| Gerente de métricas | Responsável por realizar a estimativa (e _à posteriori_, a medição) do tamanho, custo, prazo e esforço que será demandado para desenvolver o projeto | Bruno Contessoto, Leandro Alves, Paulo Markes |
| Avaliadora | Irá avaliar os artefatos produzidos durante o projeto, e dando um feedback para os desenvolvedores e o gerente, auxiliando na qualidade dos artefatos gerados futuramente | Milene Serrano | 
Tabela 4 - Descrição dos _Stakeholders_

### 3.2 - Descrição dos usuários

A tabela abaixo determina as principais responsabilidades de cada usuário além de uma breve descrição de cada um.

| Nome| Descrição| Responsabilidades|
|:-------:|:----------------:|:------------------------------------------:|
| Membro | Usuário que possui uma conta no sistema e tem acesso apenas à funcionalidades básicas | criar perfil, editar dados do perfil, excluir perfil, aceitar fazer parte de uma equipe, propor e atualizar projeto| 
| Administrador | Responsável por gerenciar a equipe, gerenciar projetos, assegurar a qualidade dos artefatos elaborados e realiza a integração entre todos os _stakeholders_, garantindo um feedback sempre que possível do desempenho de cada equipe dentro do projeto na qual está inserida, tem ainda acesso às funcionalidades dos demais usuários acima mencionados,  | criar projeto, arquivar projeto, aceitar projeto, selecionar membros do para a equipe, enviar relatório, arquivar relatório e atualizar a equipe | 
| Observador | Poderá visualizar o projeto e a equipe do projeto em que está inserido| ver projeto, ver perfil e ver equipe| 
Tabela 5 - Resumo dos usuários

### 3.3 - Principais necessidades dos usuários e envolvidos

Nessa seção será apresentado na Tabela 6 as necessidades dos usuários identificadas até o momento e as soluções propostas. A cada necessidade será atribuído um identificador para garantir a rastreabilidade das características e requisitos que surgirão a partir das necessidades.

| Identificador | Necessidade | Soluções Propostas |
|:------:|:----------------:|:--------------------------:|
| NC01 | Visualizar equipe em que está inserido | Um sistema onde o usuário possa aceitar fazer parte de uma equipe e possa ver em que equipe está inserido |
| NC02 | Gerenciar equipe | Um sistema que permita analisar uma equipe envolvida com um projeto e enviar relatórios com o desempenho de cada membro da equipe|
| NC03 | Gerenciar projetos | Um sistema onde é possível criar e/ou propor novos projetos e acompanhar o andamento dos projetos existentes|
Tabela 6 - Necessidades dos envolvidos

## 4 - Visão Geral do Produto

O objetivo principal do produto é auxiliar a InSoft a gerenciar seus membros em diversos aspectos: analisar o andamento e nível de empenho de cada um individualmente; gerenciar a execução de projetos por meio de equipes desenvolvedoras e gerenciar os projetos que estejam em andamento; bem como auxiliar na distribuição de tarefas para cada membro.

## 5 - Recursos do Produto

A partir da análise das necessidades observadas no tópico 3, foi possível determinar as características que levaram aos principais recursos do sistema, conforme pode ser observado na tabela a seguir. 

| Identificador de Necessidades | Identificador das Características | Descrição |
|:-----------:|:--------------:|:---------------------------:|
| NC01 | CR01 | Permitir a criação de um perfil |
       | CR02 | Permitir fazer parte de uma equipe |
       | CR03 | Permitir visualizar informações da equipe (em que está inserido) |
| NC02 | CR04 | Permitir atualizar os dados da equipe, quando necessário |
       | CR05 | Permitir o envio de relatórios de acompanhamento de equipe |
       | CR06 | Permitir o arquivamento de relatórios de acompanhamento de equipe |       
       | CR07 | Convidar membros para fazer parte da equipe de desenvolvimento de um projeto |
| NC03 | CR08 | Criar um projeto |
       | CR09 | Determinar uma equipe para projeto criado |
       | CR10 | Elaborar proposta de projeto|
       | CR11 | Aprovar Projeto |
       | CR12 | Acompanhar os projetos que estão em andamento |
       | CR13 | Atualizar dados do projeto |
       | CR14 | Arquivar projetos quando cancelados ou finalizados |
       
Tabela 7 - Características do Sistema proposto

## 6 - Requisitos Funcionais

A tabela contida nessa seção apresenta todos os requisitos identificados a partir das características, mostrando as funcionalidades que estarão presentes no sistema.

| Identificador da Característica | Identificador dos Requisitos | Descrição |
|:-----------:|:-----------:|:-------------------------:|
| CR01 | RF01 | O sistema deverá permitir que o membro crie um perfil no sistema |
|      | RF02 | O sistema deverá permitir que o membro edite o seu perfil |
|      | RF03 | O sistema deverá permitir que o membro exclua o seu perfil |
|      | RF04 | O sistema deverá permitir que o observador visualize o perfil dos membros da equipe em que ele está inserido|
| CR02 | RF05 | O sistema deverá permitir que o membro entre em uma equipe |
|      | RF06 | O sistema deverá permitir que o membro saia de uma equipe |
| CR03 | RF07 | O sistema deverá permitir que o observador de equipe visualize as informações da equipe em que está inserido |
| CR04 | RF08 | O sistema deverá permitir que o administrador da equipe atualize as informações da equipe|
| CR05 | RF09 | O sistema deverá permitir que o administrador envie o relatório de acompanhamento de equipe|
| CR06 | RF10 | O sistema deverá permitir que o administrador arquive o relatório de acompanhamento de equipe|
| CR07 | RF11 | O sistema deverá permitir que o administrador selecione membros para compor a equipe que irá desenvolver o projeto|
| CR08 | RF12 | O sistema deverá permitir que o administrador crie um projeto|
| CR09 | RF13 | O sistema deverá criar uma equipe para o projeto criado|
| CR10 | RF14 | O sistema deverá permitir que o membro e/ou equipe elabore uma proposta de projeto|
| CR11 | RF15 | O sistema deverá permitir que o administrador aprove um projeto proposto|
| CR12 | RF16 | O sistema deverá permitir que o administrador acompanhe os projetos em andamento|
| CR13 | RF17 | O sistema deverá permitir que o administrador atualize os dados do projeto|
| CR14 | RF18 | O sistema deverá permitir que o administrador arquive um projeto cancelado ou finalizado|
Tabela 8 - Requisitos Funcionais do sistema

## 7 - Referências


