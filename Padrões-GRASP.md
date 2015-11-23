## 1. Introdução

Os padrões GRASP englobam uma série de princípios baseados em conceitos de Orientação a Objetos. Partindo de análises que procuram definir quais as obrigações dos diferentes tipos de objetos em uma aplicação, estes patterns disponibilizam uma série de recomendações que procuram favorecer a obtenção de sistemas melhor estruturados.


## 2. Padrões Identificados


Princípios identificados e aplicados ao _GradPlanner_:

* Especialista na Informação;
* Alta Coesão;
* Baixo Acoplamento;
* Indireção.


## 3. Aplicação dos Padrões


#### Especialista na Informação/Expert

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Quem deve ter a responsabilidade sob um dado comportamento?|Quem deve ter a responsabilidade de ter as informações do usuário que não são necessárias para o login?|
|**Solução**|Atribuir a responsabilidade ao especialista da informação.|DescricaoUsuario deve deve conter as demais informações de usuário|

![](https://github.com/ProjetoQuetzal/Docs-Imagens/blob/master/Especialista.png)

DescricaoUsuario contém informações que serão usadas para os métodos criarPerfil(),verPerfil() e editarPerfil() do classe usuário. Dessa forma o usuário só terá as informações necessárias para iniciar uma sessão, login e passaword.

---

#### Indireção


| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Como desacoplar os objetos (enfraquecer o acoplamento) e aumentar as chances de reutilização?|Como desacoplar OperacoesPapel e Papel?|
|**Solução**|Utilizar um objeto intermediário entre dois objetos.|Utilizarom objeto intermediário PermissaoPapel|

![](https://github.com/ProjetoQuetzal/Docs-Imagens/blob/master/Indirecao.png)

PermissaoPapel realiza a intermediação entre Papel e OperacoesPapel de forma que as operações serão disponibilizadas de acordo com o papel que o usuário tem dentro de uma determinada equipe.

---
### Demais Princípios
 
Os demais princípios _GRASP_ são resultado da aplicação dos padrões anteriores.

* Alta Coesão
* Baixo Acoplamento