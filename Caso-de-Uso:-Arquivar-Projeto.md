#Especificação de caso de uso - Arquivar Projeto

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 30/09/2015| 0.1| Criação do Documento| Paulo Markes|

**Descrição:**

Esse caso de uso permite ao administrador de um projeto arquivá-lo.
	
**Ator Principal:**

Administrativo.

**Pré-condições:**

1. O usuário deverá ser o administrador do projeto que deseja arquivar.

**Fluxo Principal - Arquivar Projeto:**

1. O administrador seleciona a opção arquivar projeto.
2. O sistema exclui a(s) equipe(s) associada(s) ao projeto.
3. O sistema arquiva o projeto.
4. O sistema envia uma mensagem ao administrador do projeto.**[MSG01]**
5. O caso de uso é encerrado.

**Mensagens**

**MSG 01 -** "O projeto foi arquivado com sucesso."

**Pós-condições:**

O projeto é arquivado.