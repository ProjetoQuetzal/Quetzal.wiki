#Especificação de caso de uso - Cadastrar Perfil

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 13/09/2015| 0.1| Criação do Documento| João Guilherme|

**Descrição:**

Esse caso de uso permite um membro da empresa criar seu perfil para login.
	
**Ator Principal:**

Membro da empresa.

**Pré-condições:**

Não há pré-condições para realizar este caso de uso.

**Fluxo Principal - Cadastrar perfil:**

1. O usuário seleciona a opção para criar um perfil.
2. O sistema apresenta o formulário para cadastro de perfil.
3. O usuário preenche o formulário para cadastro de perfil e aciona a opção salvar.**[FE1]****[RN03]**
4. O sistema salva o perfil e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário deixa algum campo em branco e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 3 do fluxo principal.
4. O fluxo de exceção é encerrado.
	
**Mensagens**

**MSG01** - "Perfil criado. Entre no e-mail informado para confirmar seu cadastro."

**MSG02** - "Todos os campos devem ser preenchidos."


**Dados do formulário**

1. Nome.
2. Sobrenome.
3. Nome de usuário.
4. Senha.
5. Matricula.
6. Data de nascimento.
7. Email.
8. Telefone de contato.
9. Endereço

**Pós-condições:**

O sistema deve enviar um e-mail ao membro para que ele confirme seu cadastro.