#Especificação de caso de uso - Sair da Equipe

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 29/09/2015| 0.1| Criação do Documento| Paulo Markes|
| 29/09/2015| 0.2| Edição do Documento| João Guilherme|

**Descrição:**

Esse caso de uso permite um membro solicitar sair da equipe de um projeto.
	
**Ator Principal:**

Membro.

**Pré-condições:**

1. O membro precisa estar inserido em uma equipe.
2. O membro precisa estar logado no sistema.

**Fluxo Principal - Sair da Equipe:**

1. O membro acessa as equipes em que está inserido.
2. O sistema apresenta a lista de equipes que este está inserido.
3. O membro acessa a funcionalidade para sair da equipe na equipe que deseja sair.
4. O sistema apresenta a mensagem **[MSG01]**.
5. O membro confirma a solicitação. **[FA01]**
6. O sistema apresenta a mensagem **[MSG02]**, envia a solicitação ao administrador e retorna para lista de equipes.
7. O caso de uso é encerrado.

**Fluxo Alternativo 01 - FA01**

1. O membro cancela a solicitação.
2. O sistema retorna para a lista de equipes.
3. O fluxo alternativo é encerrado.

**Mensagens**

**MSG 01 -** "Deseja enviar uma solicitação ao administrador para sair desta equipe?"

**MSG 02 -** "Solicitação enviada!"

**Pós-condições:**
Não se aplica.