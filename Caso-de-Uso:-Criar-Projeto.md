#Especificação de caso de uso - Criar Projeto

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 13/09/2015| 0.1| Criação do Documento| Bruno Contessotto|

**Descrição:**

Esse caso de uso permite um administrador criar um projeto. Neste caso, o projeto não tem que passar por aceite.
	
**Ator Principal:**

Administrador

**Pré-condições:**

1. Estar logado no sistema.

**Fluxo Principal - Criar Projeto:**

1. O administrador seleciona a opção de criar um novo projeto.
2. O sistema informa ao administrador os dados que precisam ser preenchidos.
3. O administrador preenche os dados.**[FE01]**
4. O administrador seleciona a opção de confirmação.
5. O sistema cria um novo projeto com os dados informados.
6. O sistema cria uma equipe nova a partir do projeto criado.
7. O sistema adiciona o administrador como administrador da equipe nova criada.
8. O sistema informa ao administrador a mensagem de projeto e equipe nova criada.**[MSG01]**
9. O caso de uso é terminado.

**Fluxo de Exceção 1(FE1):**

1. O administrador não informa os dados necessários para a criação do projeto
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 2 do fluxo principal.
4. O fluxo de exceção é encerrado.
	
**Mensagens**

**MSG01** - "Projeto e equipe [**nome do projeto**] foram criadas."

**MSG02** - "Dados necessários não foram preenchidos."


**Dados da Proposta do projeto**

1. nome - nome do projeto proposto.
2. descrição - descrição do projeto proposto.

**Pós-condições:**

Não há pós-condições para este caso de uso.