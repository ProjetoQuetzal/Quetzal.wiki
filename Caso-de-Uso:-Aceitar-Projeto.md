#Especificação de caso de uso - Aceitar Projeto
##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 30/09/2015| 0.1| Criação do Documento| Bruno Contessotto|

**Descrição:**

Esse caso de uso permite um administrador a aceitar um projeto proposto.
	
**Ator Principal:**

Administrador.

**Pré-condições:**

1. Estar logado no sistema.
2. Existir proposta de projeto.

**Fluxo Principal - Aceitar Projeto:**

1. O administrador seleciona a opção de visualizar propostas de projeto.
2. O sistema informa ao administrador os projetos propostos.
3. O administrador seleciona um projeto proposto.
4. O sistema informa ao administrador os dados do projeto proposto selecionado.
5. O administrador seleciona a opção de confirmar criação de projeto.**[FA01]**
6. O sistema torna o projeto oculto como ativo.
7. O sistema torna a equipe do projeto como aberta.
8. O sistema informa ao administrador a mensagem de projeto aceito.**[MSG01]**
9. O sistema informa ao membro criador da proposta uma mensagem de proposta aceita. **[MSG02]**
10. O caso de uso é terminado.

**Fluxo Alternativo 01 [FA01]- Recusar Projeto**

1. O administrador recusa a proposta de projeto.
2. O sistema solicita uma breve descrição ao administrador.
3. O administrador informa a breve descrição do por que a proposta foi recusada.
4. O sistema informa ao membro criador da proposta a recusa e a descrição feita pelo administrador. **[MSG03]**
5. O administrador recebe uma mensagem informando sobre a recusa do projeto.**[MSG04]**
6. O fluxo alternativo é encerrado.

**Mensagens**

**MSG 01 -** "Projeto **[NOME DO PROJETO]** aceito."

**MSG 02 -** "A proposta de projeto **[NOME DO PROJETO]** foi aceita pelos administradores."

**MSG 03 -** "A proposta de projeto **[NOME DO PROJETO]** foi recusada pelos administradores.
**[DESCRIÇÃO/MOTIVO]**"

**MSG 04 -** "Projeto **[NOME DO PROJETO]** recusado."

**Pós-condições:**
1. Caso aceito, o projeto proposto torna-se visível aos outros membros e observadores.