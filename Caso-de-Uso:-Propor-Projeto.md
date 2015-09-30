#Especificação de caso de uso - Propor Projeto

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 29/09/2015| 0.1| Criação do Documento| Bruno Contessotto|

**Descrição:**

Esse caso de uso permite um membro da empresa propor a criação de um projeto.
	
**Ator Principal:**

Membro.

**Pré-condições:**

Estar logado no sistema.

**Fluxo Principal - Propor projeto:**

1. O membro seleciona a opção de propor um projeto.
2. O sistema cria um projeto oculto com equipe fechada para o membro.
3. O membro preenche a proposta do projeto.
4. O sistema salva a proposta do projeto.
5. O membro seleciona a opção de enviar proposta.
6. O sistema envia um alerta de nova proprosta para os administradores.
7. O caso de uso é encerrado.
	

**Dados da Proposta do projeto**

1. **nome** - nome do projeto proposto.
2. **descrição** - descrição do projeto proposto.

**Pós-condições:**

O sistema deve envia a proposta de projeto para os administradores.