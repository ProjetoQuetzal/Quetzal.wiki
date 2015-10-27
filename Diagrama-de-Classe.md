## Diagrama de Classe

### Histórico de Versão

| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 13/09/2015| 0.1| Criação do Diagrama| Bruno Contessotto|
| 26/10/2015| 0.2| RBAC1 e Composite adicionado| Bruno Contessotto|
***

### 1 - Introdução

O Diagrama de Classe é um driagrama estrutural estático, que representa uma visão estáticada do sistema. Mas sua utilização não é apenas para visualização, ou descrever e documentar diferentes aspectos do sistema, mas também para auxiliar no desenvolver do código executavel do software.
Em sua composição contêm coleções de classes, interfaces, associações, colaboração e restrições que descrevem o sistema como um todo.

### 2 - Propósito

Como dito antes, o Diagrama de Classes é um diagrama estático, que ajuda na análise e _design_ da visão estática do sistema, descreve suas responsabilidades e operações, e auxilia tanto no desenvolver quanto na engenharia reversa de um sistema. 

### 3 - O Diagrama de Classe do Sistema Quetzal
![](https://github.com/ProjetoQuetzal/Docs-Imagens/blob/master/diagrama_classe.jpg)

### 4 - Padrões de _Design_

4.1. **Padrões _Gang of Four_**

Os padrões de projeto _GoF_ refletem situações recorrentes em projetos Orientado a Objetos, e formam um cantálogo de boas práticas em relação a sua arquitetura.

4.1.1 **_Composite_**

O padrão _composite_ é um padrão _GoF_ de estrutura utilizado para representar hierarquias de todo-parte.
No sistema Quetzal identificamos a necessidade de utilização para tal padrão para melhor representar os diferentes papéis que um usuário pode ter no sistema, onde:
>**_Component:_** Representado pela classe **_Role_**, é a interface dos possíveis papéis

>**_Composite:_** Representado pela classe **_Role_Administrator_**, é o composto de controle de papéis

>**_Leafs:_** Representado pelas classes **_Role_Member_** e **_Role_Observer_**, são as menores partes dos papéis

4.2.**Padrão de Controle de Acesso Baseado em Papéis - _RBAC_**

