### Histórico de Versão

| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 08/10/2015| 0.1| Criação do documento| João Guilherme|

## 1 Introdução
   O documento de especificação suplementar é o responsável por englobar as características de um software que não estão inclusas no documento de caso de uso ou no documento de visão. Este documento, então, apresentará características não associadas às funcionalidades do software.
   Após a leitura deste documento, o leitor deverá ser capaz de compreender todo o funcionamento do sistema quando se pensa em Requisitos Não Funcionais. Requisitos estes que são apresentados pela sigla FURPS.

### 1.1 Escopo
   Este documento é referente à segunda Iteração do projeto Quetzal, e está relacionado aos casos de uso listados na wiki do projeto.

### 1.2 Visão Geral
   O documento a seguir está organizado em cinco sessões representando cada um dos aspectos ao qual o documento irá tratar.

#### Comportamento
   Nesta sessão serão tratados comportamentos que o sistema deve ter que não são exclusivos a um caso de uso.

#### Usabilidade
   Esta sessão tratará de requisitos específicos a usabilidade do sistema, aplicando métricas para que os mesmos possam ser medidos e validados.

#### Confiabilidade
   Esta sessão será responsável por expor as qualidades referentes ao desempenho do sistema, tanto em relação a tempo de execução quanto em relação ao número de consultas por operação.

#### Questões de dimensionamento
   Na última sessão documento serão descritas as expectativas futuras de crescimento do projeto, assim como riscos e questões a serem observadas e cuidadas.

## 2 Usabilidade
   Usabilidade de um sistema de software se refere a facilidade na qual um usuário irá interagir com o mesmo. Esta facilidade é o que garante a eficiência no uso do sistema por um usuário leigo, ou seja, que nunca utilizou o sistema do projeto Quetzal. Existem muitas formas de maximizar a Usabilidade do sistema, tais como apresentar opção de treinamento, opção de ajuda, disposição dos itens de forma a facilitar o reconhecimento do usuário e etc.
   
   Para o projeto Quetzal serão usadas as métricas de necessidade de treinamento, acessibilidade e quantidade de cliques.

-Necessidade de treinamento

O sistema será desenvolvido para que nenhum usuário necessite de treinamento para utilizá-lo, tendo todas as suas funcionalidades em fácil acesso e auto-explicativas, para que assim o usuário se sinta confortável em utilizar o software numa frequência regular.

-Quantidade de cliques

Para que o usuário possa utilizar uma das funcionalidades do sistema, não deve ser necessário utilizar mais de 5 cliques a partir da tela inicial.

## 3 Confiabilidade

A confiabilidade de um software pode ser medida desde quanto tempo o mesmo ficará disponível até a veracidade de suas informações. Outra forma de observar a confiabilidade do sistema é medindo o espaço de tempo entre um bug e outro durante o funcionamento do sistema.
Para o projeto Quetzal serão utilizadas a métrica de tempo de disponibilidade.

-Tempo de disponibilidade

O sistema deve estar disponível por no mínimo 95,00% do tempo, gerando assim a confiança no usuário de que sempre poderá contar com a ferramenta.

## 4 Desempenho
O desempenho de um software pode ser medido por diversas métricas, para o projeto Quetzal serão utilizadas as métricas de tempo de resposta de uma transação e capacidade de acessos simultâneos.

-Tempo de resposta

Nesta parte iremos separar o tempo de resposta em tempo médio e tempo máximo, para que assim possamos ter um referencial bem definido na hora de fazer a verificação e validação do sistema.

Tempo de reposta médio entre as transações do sistema deverá ser de 0,5 segundos, enquanto o tempo máximo para uma transação não deve ser superior a 1 segundo.

-Número de acessos simultâneos

O sistema deve ser capaz de suportar inicialmente 500 acessos simultâneos, valor este que após os testes de estress ocorrem pode ser aumentado.

## 5 Questões de dimensionamento

A possibilidade de ampliação do projeto não é possível ser mapeada, devido a isso o sistema deve ser desenvolvido de forma que permita a criação de novos pacotes e plugins para as novas funcionalidades sem ter que ser editada a parte original do software, permitindo assim inclusive auxílio externo a equipe de desenvolvimento.





