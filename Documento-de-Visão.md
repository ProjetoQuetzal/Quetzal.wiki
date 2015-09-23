
### Histórico de Versão

| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 11/09/2015| 0.1| Criação do Documento| Paulo Markes|
| 13/09/2015| 0.2| Criação do esqueleto do documento| Paulo Markes|
| 13/09/2015| 1.0| Elaboração do documento| Paulo Markes|
| 13/09/2015| 1.1| Alteração no Quadro de descrição dos _stakeholders_| Paulo Markes|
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
| Membro | Usuário que possui uma conta no sistema e tem acesso apenas à funcionalidades básicas | criar cadastro, editar dados do cadastro, excluir conta, aceitar fazer parte de uma equipe| 
| Membro de Equipe |Usuário que está inserido dentro da equipe de um projeto, tem acesso à todas as funcionalidades do Membro comum e tem algumas a mais |atualizar informações do projeto, ver projeto inserido | 
| Gerente de projeto | Responsável por gerenciar a equipe, assegurar a qualidade dos artefatos elaborados e realiza a integração entre todos os _stakeholders_, tem acesso às funcionalidades dos demais usuários acima mencionados | selecionar membros do projeto, gerar relatório, editar relatório, enviar relatório, excluir relatório | 
| Diretor de Projetos |Irá gerenciar todos os projetos, garantindo um feedback sempre que possível do desempenho de cada equipe dentro do projeto na qual está inserida | criar projeto, selecionar gerente, ver projetos, aprovar membros dos projetos, excluir projeto | 
Tabela 5 - Resumo dos usuários

### 3.3 - Principais necessidades dos usuários e envolvidos

Nessa seção será apresentado na Tabela 6 as necessidades dos usuários identificadas até o momento e as soluções propostas. A cada necessidade será atribuído um identificador para garantir a rastreabilidade das características e requisitos que surgirão a partir das necessidades.

| Identificador | Necessidade | Soluções Propostas |
|:------:|:----------------:|:--------------------------:|
| NC01 | Visualizar equipe em que está inserido | Um sistema onde o usuário possa aceitar fazer parte de uma equipe e possa ver em que equipe está inserido |
| NC02 | Gerenciar equipe | Um sistema que permita analisar uma equipe envolvida com um projeto e elaborar relatórios com o desempenho de cada um na equipe|
| NC03 | Gerenciar projetos | Um sistema onde é possível criar novos projetos e acompanhar o andamento dos projetos existentes|
Tabela 6 - Necessidades dos envolvidos

## 4 - Visão Geral do Produto

O objetivo principal do produto é auxiliar a InSoft a gerenciar seus membros em diversos aspectos: analisar o andamento e nível de empenho de cada um individualmente; gerenciar a execução de projetos por meio de equipes desenvolvedoras e gerenciar os projetos que estejam em andamento; bem como auxiliar na distribuição de tarefas para cada membro.

## 5 - Recursos do Produto

A partir da análise das necessidades observadas no tópico 3, foi possível determinar as características que levaram aos principais recursos do sistema, conforme pode ser observado na tabela a seguir. 

| Identificador de Necessidades | Identificador das Características | Descrição |
|:-----------:|:--------------:|:---------------------------:|
| NC01 | CR01 | Permitir a criação de um cadastro |
       | CR02 | Permitir fazer parte de uma equipe |
       | CR03 | Permitir visualizar informações do projeto (em que está inserido) |
       | CR04 | Permitir atualizar os dados do projeto, quando necessário |
| NC02 | CR05 | Manter os relatórios de acompanhamento de equipe |
       | CR06 | Selecionar membros para fazer parte da equipe de desenvolvimento de um projeto específico |
| NC03 | CR07 | Criar um projeto |
       | CR08 | Determinar um gerente ao projeto criado |
       | CR09 | Aprovar equipe proposta pelo gerente da equipe ligada ao projeto |
       | CR10 | Acompanhar os projetos que estão em andamento |
       | CR11 | Excluir projetos quando cancelados |
Tabela 7 - Características do Sistema proposto

## 6 - Requisitos Funcionais

A tabela contida nessa seção apresenta todos os requisitos identificados a partir das características, mostrando as funcionalidades que estarão presentes no sistema.

| Identificador da Característica | Identificador dos Requisitos | Descrição |
|:-----------:|:-----------:|:-------------------------:|
| CR01 | RF01 | O sistema deverá permitir que o membro crie um cadastro |
|      | RF02 | O sistema deverá permitir que o membro edite o seu cadastro |
|      | RF03 | O sistema deverá permitir que o membro exclua o cadastro |
| CR02 | RF04 | O sistema deverá permitir que o membro participe de uma equipe |
| CR03 | RF05 | O sistema deverá permitir que o membro de equipe visualize as informações do projeto em que está inserido |
| CR04 | RF06 | O sistema deverá permitir que o membro de equipe atualize as informações do projeto |
| CR05 | RF07 | O sistema deverá permitir que o gerente crie o relatório de acompanhamento do projeto |
|      | RF08 | O sistema deverá permitir que o gerente edite o relatório de acompanhamento do projeto |
|      | RF09 | O sistema deverá permitir que o gerente envie o relatório de acompanhamento do projeto |
|      | RF10 | O sistema deverá permitir que o gerente exclua o relatório de acompanhamento do projeto |
| CR06 | RF11 | O sistema deverá permitir que o gerente selecione membros para compor a equipe que irá desenvolver o projeto |
| CR07 | RF12 | O sistema deverá permitir que o Diretor de Projetos crie um projeto |
| CR08 | RF13 | O sistema deverá permitir que o Diretor de Projetos selecione um gerente para o projeto |
| CR09 | RF14 | O sistema deverá permitir que o Diretor de Projetos aprove a equipe proposta pelo gerente da equipe ligado ao projeto |
| CR10 | RF15 | O sistema deverá permitir que o Diretor de Projetos acompanhe os projetos em andamento |
| CR11 | RF16 | O sistema deverá permitir que o Diretor de Projetos exclua um projeto cancelado |
Tabela 8 - Requisitos Funcionais do sistema

## 7 - Referências


