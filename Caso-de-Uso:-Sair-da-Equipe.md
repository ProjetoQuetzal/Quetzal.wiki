#Especificação de caso de uso - Sair da Equipe

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 29/09/2015| 0.1| Criação do Documento| Paulo Markes|

**Descrição:**

Esse caso de uso permite um membro sair da equipe de um projeto.
	
**Ator Principal:**

Membro.

**Pré-condições:**

1. O membro precisa estar inserido em uma equipe.

**Fluxo Principal - Sair da Equipe:**

1. O membro solicita sair da equipe.
2. O sistema envia um aviso para o administrador.**[MSG02]**
3. O administrador recebe o aviso que o membro saiu da equipe.
4. O caso de uso é encerrado.

**Mensagens**

**MSG 01 -** "O membro **[NOME DO MEMBRO]** saiu do projeto **[NOME DO PROJETO]**."

**Pós-condições:**
O membro é removido da equipe.