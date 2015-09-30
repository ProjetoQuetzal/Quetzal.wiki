#Especificação de caso de uso - Editar Projeto

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 13/09/2015| 0.1| Criação do Documento| Bruno Contessotto|

**Descrição:**

Esse caso de uso permite um membro da equipe edite um projeto.
	
**Ator Principal:**

Membro.

**Pré-condições:**

1. Estar logado no sistema.

**Fluxo Principal - Editar Projeto:**

1. O usuário seleciona a opção para editar projeto.
2. O sistema apresenta a página para edição de projeto.
3. O usuário edita e aciona a opção salvar.**[FE1]****[RN03]**
4. O sistema salva o projeto e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário edita o formulário,deixa algum campo em branco obrigatório e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 2 do fluxo principal.
4. O fluxo de exceção é encerrado.
	
**Mensagens**

**MSG01** - "Alterações salvas."

**MSG02** - "Todos os campos obrigatórios devem ser preenchidos."

**Dados da Proposta do projeto**

1. nome - nome do projeto proposto. (obrigatório)
2. descrição - descrição do projeto proposto.

**Pós-condições:**

Não se aplica.