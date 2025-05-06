### Revisão do Veículo

| **Nome da Tarefa**                       | Revisão do Veículo                             |
|------------------------------------------|-----------------------------------------------|
| **Dados de entrada**                     | Veículo devolvido no sistema                  |
| **Detalhamento do passo a passo da tarefa** | - Funcionário seleciona o veículo devolvido no sistema<br>- Sistema apresenta opções para editar informações do carro (quilometragem, status, detalhes)<br>- Funcionário edita as informações conforme o estado atual do veículo<br>- Sistema salva as informações<br>- Sistema altera o status do veículo conforme a seleção do funcionário |
| **Dados de saída**                       | Informações atualizadas do veículo            |

---

### Alugar Veículo

| **Nome da Tarefa**                       | Alugar Veículo                                 |
|------------------------------------------|-----------------------------------------------|
| **Dados de entrada**                     | Data, hora, local de retirada e período de aluguel |
| **Detalhamento do passo a passo da tarefa** | - Cliente seleciona a data, hora e local de retirada do veículo e o período de aluguel<br>- Sistema apresenta os veículos disponíveis com valores<br>- Cliente escolhe o veículo desejado<br>- Sistema fornece a descrição completa do veículo<br>- Cliente seleciona a opção de pagamento<br>- Sistema exibe as formas de pagamento disponíveis<br>- Cliente escolhe a forma de pagamento e realiza o pagamento<br>- Sistema confirma o pagamento e envia e-mail de confirmação |
| **Dados de saída**                       | Reserva do veículo confirmada, pagamento realizado |

---

### Verificação de Documentos

| **Nome da Tarefa**                       | Verificação de Documentos                      |
|------------------------------------------|-----------------------------------------------|
| **Dados de entrada**                     | Documentação do cliente, número do pedido     |
| **Detalhamento do passo a passo da tarefa** | - Cliente apresenta documentação e número do pedido<br>- Funcionário seleciona o número do pedido no sistema<br>- Sistema exibe os dados da locação (cliente e veículo)<br>- Funcionário verifica a veracidade da documentação<br>- Se válida, o status é alterado para “retirado” e o veículo é liberado para o cliente |
| **Dados de saída**                       | Documentação validada, status do veículo alterado |

---

### Devolução da Locação

| **Nome da Tarefa**                       | Devolução da Locação                          |
|------------------------------------------|-----------------------------------------------|
| **Dados de entrada**                     | Veículo locado e em uso pelo cliente          |
| **Detalhamento do passo a passo da tarefa** | - Cliente retorna o veículo<br>- Funcionário acessa a opção de devolução de locação<br>- Sistema exibe as informações da reserva<br>- Funcionário realiza revisão do veículo<br>- Sistema calcula eventuais cobranças extras (atraso, combustível)<br>- Funcionário conclui a devolução alterando o status e finalizando o contrato |
| **Dados de saída**                       | Status do veículo alterado para “Disponível” ou “Em Manutenção”, contrato finalizado |

---

### Realizar Login

| **Nome da Tarefa**                       | Realizar Login                                |
|------------------------------------------|-----------------------------------------------|
| **Dados de entrada**                     | E-mail e senha                               |
| **Detalhamento do passo a passo da tarefa** | - Usuário acessa a tela de login<br>- Insere e-mail e senha<br>- Sistema valida as credenciais<br>- Se válidas, cria a sessão e redireciona para o dashboard |
| **Dados de saída**                       | Sessão válida iniciada, permissões carregadas |

---

### Cadastro

| **Nome da Tarefa**                       | Cadastro                                      |
|------------------------------------------|-----------------------------------------------|
| **Dados de entrada**                     | Nome, e-mail, senha, documentos               |
| **Detalhamento do passo a passo da tarefa** | - Usuário acessa a tela de cadastro<br>- Preenche os dados solicitados<br>- Sistema valida o formulário<br>- Sistema envia e-mail de ativação<br>- Usuário clica no link e a conta é ativada |
| **Dados de saída**                       | Conta criada e ativada                        |

---

### Cadastro de Veículos

| **Nome da Tarefa**                       | Cadastro de Veículos                          |
|------------------------------------------|-----------------------------------------------|
| **Dados de entrada**                     | Informações do veículo                       |
| **Detalhamento do passo a passo da tarefa** | - Fornecedor seleciona a opção de cadastrar veículo<br>- Sistema fornece um formulário para preenchimento<br>- Fornecedor preenche todos os campos e confirma o cadastro<br>- Sistema cadastra o veículo<br>- Veículo fica disponível para aluguel |
| **Dados de saída**                       | Veículo cadastrado e disponível para aluguel |
