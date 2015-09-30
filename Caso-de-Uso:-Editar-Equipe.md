#Especificação de caso de uso - Editar Equipe

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 13/09/2015| 0.1| Criação do Documento| João Guilherme|
|30/09/2015|0.2|Transformando o caso de uso em - Editar equipe | Bruno Contessotto Bragança Pinheiro|

**Descrição:**

Esse caso de uso permite ao administrador alterar informações da equipe em questão.
	
**Ator Principal:**

Administrador.

**Pré-condições:**


**Fluxo Principal - Editar Equipe :**

1. O administrador seleciona a opção editar equipe.
2. O sistema apresenta os dados da equipe a serem alterados.
3. O administrador alterar os dados necessários. **[FE01]**
4. O administrador aciona a opção salvar.
5. O sistema apresenta uma mensagem de alteração de dados. **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário altera os dados, deixando dados obrigatórios em branco.
2. O sistema apresenta a mensagem de erro.**[MSG02]**
3. O sistema retorna ao passo 2 do fluxo principal.
4. O fluxo de exceção é encerrado.

**Dados apresentados**

1. Nome da equipe (Obrigatório).
2. Descrição da Equipe.
3. Lista com membros da equipe para mudança de permissão (membro, observador, administrador).
	
**Mensagens**

**MSG01** - "Dados alterados com sucesso."

**MSG02** - "Campos obrigatórios em branco."


**Pós-condições:**

Não há pós-condições.