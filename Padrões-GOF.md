## 1. Introdução

Os padrões "GoF" são organizados em famílias de padrões: de criação, estruturais e comportamentais. Os padrões de criação são relacionados à criação de objetos, os estruturais tratam das associações entre classes e objetos e os comportamentais das interações e divisões de responsabilidades entre as classes ou objetos.
Um padrão "GoF" também é classificado segundo o seu escopo; de classe ou de objeto. Nos padrões com escopo de classe os relacionamentos que definem este padrão são definidos através de herança e em tempo de compilação . Nos padrões com escopo de objeto o padrão é encontrado no relacionamento entre os objetos definidos em tempo de execução.


## 2. Padrões Identificados


Princípios identificados e aplicados ao _GradPlanner_:

* Composite;
* Padrão de Controle de Acesso Baseado em Papéis - RBAC.


## 3. Aplicação dos Padrões


#### Composite


![](https://github.com/ProjetoQuetzal/Docs-Imagens/blob/master/Composite.png)

Na imagem acima fica evidenciado que o composite é o PapelAdministrador já que os demais papeis só existirão quando o PapelAdministrador existir. Pensando no software em si, quando um usuário cria seu perfil ele já é guiado automaticamente para criar a equipe em que ele é administrador, a partir dai ele vai adicionar os demais usuários em sua equipe definindo o papel destes(membro ou observador).

---

#### Padrão de Controle de Acesso Baseado em Papéis - RBAC


![](https://github.com/ProjetoQuetzal/Docs-Imagens/blob/master/RBAC.png)

No sistema Quetzal foi encontrado a necessidade de implementar um padrão RBAC1, ou hierárquico. O padrão é baseado em papéis que são atribuídos a usuários, cada papel tem sua permissões e estas permissões trazem as operações que podem ser feitas por esse papel. 

---