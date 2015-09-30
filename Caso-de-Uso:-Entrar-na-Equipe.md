#Especificação de caso de uso - Entrar na Equipe

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 29/09/2015| 0.1| Criação do Documento| Paulo Markes|

**Descrição:**

Esse caso de uso permite um membro entrar na equipe de um projeto.
	
**Ator Principal:**

Membro.

**Pré-condições:**

1. O membro precisa ser convidado para participar da equipe.

**Fluxo Principal - Entrar na Equipe:**

1. O membro aceita o convite para participar da equipe.**[FA01]**
2. O sistema envia um aviso para o administrador.**[MSG02]**
3. O administrador recebe o aviso que o membro aceitou entrar na equipe.
4. O caso de uso é encerrado.

**Fluxo Alternativo 01 [FA01]- Recusar convite**

1. O membro recusa o convite para participar da equipe.
2. O administrador recebe uma mensagem informando sobre a recusa do membro.**[MSG03]**
3. O fluxo alternativo é encerrado.

**Mensagens**

**MSG 01 -** "Você foi convidado para participar da equipe do Projeto **[NOME DO PROJETO]**! Deseja confirmar sua participação?"

**MSG 02 -** "O membro **[NOME DO PROJETO]** aceitou seu convite para participar da equipe do Projeto **[NOME DO PROJETO]**."

**MSG 03 -** "O membro **[NOME DO PROJETO]** recusou seu convite para participar da equipe do Projeto **[NOME DO PROJETO]**."

**Pós-condições:**

O membro é inserido à equipe.