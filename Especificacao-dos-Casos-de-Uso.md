### **UC-01 - Revisão do Veículo**

| **Identificação**   | UC-01 - Revisão do Veículo                             |
|---------------------|--------------------------------------------------------|
| **Função**          | Revisar o estado do veículo devolvido                 |
| **Atores**          | Funcionário                                            |
| **Pré-condição**    | Funcionário logado e o veículo devolvido no sistema    |
| **Pós-condição**    | Informações do veículo atualizadas no sistema         |
| **Fluxo Principal** | - Funcionário seleciona o veículo devolvido no sistema<br>- Sistema apresenta opções para editar as informações do veículo (quilometragem, status, detalhes)<br>- Funcionário edita as informações conforme o estado do veículo<br>- Sistema salva as informações<br>- Sistema altera o status do veículo conforme a seleção do funcionário |
| **Fluxo Alternativo** | Caso o funcionário não edite todas as informações, o sistema exibe uma mensagem de erro. |
| **Fluxo de Exceção** | Se as informações não forem salvas corretamente, o sistema exibe uma mensagem de falha e tenta salvar novamente. |

---

### **UC-02 - Alugar Veículo**

| **Identificação**   | UC-02 - Alugar Veículo                                |
|---------------------|-------------------------------------------------------|
| **Função**          | Realizar o aluguel de um veículo para o cliente      |
| **Atores**          | Cliente                                              |
| **Pré-condição**    | Cliente logado                                        |
| **Pós-condição**    | Veículo reservado e pagamento realizado               |
| **Fluxo Principal** | - Cliente seleciona data, hora, local de retirada e período de aluguel<br>- Sistema apresenta veículos disponíveis e seus valores<br>- Cliente escolhe o veículo desejado<br>- Sistema fornece a descrição completa do veículo<br>- Cliente escolhe a forma de pagamento<br>- Sistema apresenta formas de pagamento<br>- Cliente realiza o pagamento<br>- Sistema confirma o pagamento e envia e-mail de confirmação |
| **Fluxo Alternativo** | Caso o cliente deseje alterar a forma de pagamento, o sistema retorna às opções de pagamento. |
| **Fluxo de Exceção** | Se o pagamento falhar, o sistema notifica o cliente e não finaliza a reserva até que o pagamento seja bem-sucedido. |

---

### **UC-03 - Verificação de Documentos**

| **Identificação**   | UC-03 - Verificação de Documentos                      |
|---------------------|-------------------------------------------------------|
| **Função**          | Verificar os documentos apresentados pelo cliente    |
| **Atores**          | Funcionário                                            |
| **Pré-condição**    | Cliente fez a locação e está no estabelecimento       |
| **Pós-condição**    | Documentação validada ou recusada, veículo liberado ou não |
| **Fluxo Principal** | - Cliente apresenta documentos e número do pedido<br>- Funcionário seleciona o número do pedido no sistema<br>- Sistema exibe dados da locação<br>- Funcionário verifica os documentos<br>- Se válidos, funcionário altera o status para "retirado" e libera o veículo |
| **Fluxo Alternativo** | Caso o cliente não tenha todos os documentos, o sistema informa quais faltam. |
| **Fluxo de Exceção** | Se os documentos não forem válidos, o sistema notifica a falha e não libera o veículo. |

---

### **UC-04 - Devolução da Locação**

| **Identificação**   | UC-04 - Devolução da Locação                          |
|---------------------|-------------------------------------------------------|
| **Função**          | Processar a devolução do veículo alugado              |
| **Atores**          | Cliente, Funcionário                                  |
| **Pré-condição**    | Veículo alugado e em uso pelo cliente                 |
| **Pós-condição**    | Veículo devolvido e status atualizado no sistema     |
| **Fluxo Principal** | - Cliente retorna o veículo<br>- Funcionário acessa a tela de devolução<br>- Sistema exibe as informações da reserva<br>- Funcionário realiza revisão do veículo<br>- Sistema calcula eventuais cobranças extras (atraso, combustível)<br>- Funcionário finaliza a devolução e altera o status para "Disponível" ou "Em Manutenção" |
| **Fluxo Alternativo** | Se a data de devolução estiver ultrapassada, o sistema adiciona uma taxa de atraso. |
| **Fluxo de Exceção** | Se o sistema falhar ao atualizar o status, o funcionário deve tentar novamente e, em caso de erro persistente, notificar o suporte. |

---

### **UC-05 - Realizar Login**

| **Identificação**   | UC-05 - Realizar Login                               |
|---------------------|------------------------------------------------------|
| **Função**          | Autenticar o usuário no sistema                      |
| **Atores**          | Funcionário, Cliente, Fornecedor                     |
| **Pré-condição**    | O usuário deve estar cadastrado                      |
| **Pós-condição**    | Sessão válida iniciada e redirecionamento para o dashboard |
| **Fluxo Principal** | - Usuário acessa a tela de login<br>- Insere e-mail e senha<br>- Sistema valida as credenciais<br>- Se válidas, sistema cria uma sessão e redireciona para o dashboard |
| **Fluxo Alternativo** | Se o login falhar, o sistema exibe mensagem de erro e permite tentar novamente. |
| **Fluxo de Exceção** | Após 3 tentativas falhas, o sistema bloqueia a conta temporariamente e notifica o usuário. |

---

### **UC-06 - Cadastro**

| **Identificação**   | UC-06 - Cadastro                                     |
|---------------------|------------------------------------------------------|
| **Função**          | Criar uma conta de usuário no sistema                |
| **Atores**          | Fornecedor, Cliente                                  |
| **Pré-condição**    | Usuário não deve estar cadastrado                    |
| **Pós-condição**    | Conta criada e ativada                               |
| **Fluxo Principal** | - Usuário acessa a tela de cadastro<br>- Preenche os dados solicitados (nome, e-mail, senha, documentos)<br>- Sistema valida o formulário<br>- Sistema envia e-mail de ativação<br>- Usuário clica no link de ativação e conta é ativada |
| **Fluxo Alternativo** | Caso o e-mail já esteja cadastrado, o sistema exibe mensagem de erro. |
| **Fluxo de Exceção** | Se o formulário contiver campos incompletos, o sistema solicita que o usuário os preencha antes de tentar novamente. |

---

### **UC-07 - Cadastro de Veículos**

| **Identificação**   | UC-07 - Cadastro de Veículos                         |
|---------------------|------------------------------------------------------|
| **Função**          | Registrar um veículo no sistema para aluguel         |
| **Atores**          | Fornecedor                                           |
| **Pré-condição**    | Fornecedor logado                                    |
| **Pós-condição**    | Veículo cadastrado e disponível para aluguel         |
| **Fluxo Principal** | - Fornecedor seleciona a opção de cadastrar veículo<br>- Sistema exibe formulário para preenchimento<br>- Fornecedor preenche todos os campos e confirma<br>- Sistema cadastra o veículo<br>- Veículo fica disponível para aluguel |
| **Fluxo Alternativo** | Se algum campo não for preenchido, o sistema solicita o preenchimento obrigatório. |
| **Fluxo de Exceção** | Se o sistema falhar ao cadastrar o veículo, uma mensagem de erro será exibida e o formulário será reapresentado. |
