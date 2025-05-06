### **UC-01 - Revisão do Veículo**

| **Identificação**   | UC-01 - Revisão do Veículo                             |
|---------------------|--------------------------------------------------------|
| **Função**          | Revisar o estado do veículo devolvido                 |
| **Atores**          | Funcionário                                            |
| **Pré-condição**    | Funcionário logado e o veículo devolvido no sistema    |
| **Pós-condição**    | Informações do veículo atualizadas no sistema         |
| **Fluxo Principal** | 1. Funcionário seleciona o veículo devolvido no sistema<br>2. Sistema apresenta opções para editar as informações do veículo (quilometragem, status, detalhes)<br>3. Funcionário edita as informações conforme o estado do veículo<br>4. Sistema salva as informações<br>5. Sistema altera o status do veículo conforme a seleção do funcionário |
| **Fluxo Alternativo** | 1. Caso o funcionário não edite todas as informações, o sistema exibe uma mensagem de erro. |
| **Fluxo de Exceção** | 1. Se as informações não forem salvas corretamente, o sistema exibe uma mensagem de falha e tenta salvar novamente. |

---

### **UC-02 - Alugar Veículo**

| **Identificação**   | UC-02 - Alugar Veículo                                |
|---------------------|-------------------------------------------------------|
| **Função**          | Realizar o aluguel de um veículo para o cliente      |
| **Atores**          | Cliente                                              |
| **Pré-condição**    | Cliente logado                                        |
| **Pós-condição**    | Veículo reservado e pagamento realizado               |
| **Fluxo Principal** | 1. Cliente seleciona data, hora, local de retirada e período de aluguel<br>2. Sistema apresenta veículos disponíveis e seus valores<br>3. Cliente escolhe o veículo desejado<br>4. Sistema fornece a descrição completa do veículo<br>5. Cliente escolhe a forma de pagamento<br>6. Sistema apresenta formas de pagamento<br>7. Cliente realiza o pagamento<br>8. Sistema confirma o pagamento e envia e-mail de confirmação |
| **Fluxo Alternativo** | 1. Caso o cliente deseje alterar a forma de pagamento, o sistema retorna às opções de pagamento. |
| **Fluxo de Exceção** | 1. Se o pagamento falhar, o sistema notifica o cliente e não finaliza a reserva até que o pagamento seja bem-sucedido. |

---

### **UC-03 - Verificação de Documentos**

| **Identificação**   | UC-03 - Verificação de Documentos                      |
|---------------------|-------------------------------------------------------|
| **Função**          | Verificar os documentos apresentados pelo cliente    |
| **Atores**          | Funcionário                                            |
| **Pré-condição**    | Cliente fez a locação e está no estabelecimento       |
| **Pós-condição**    | Documentação validada ou recusada, veículo liberado ou não |
| **Fluxo Principal** | 1. Cliente apresenta documentos e número do pedido<br>2. Funcionário seleciona o número do pedido no sistema<br>3. Sistema exibe dados da locação<br>4. Funcionário verifica os documentos<br>5. Se válidos, funcionário altera o status para "retirado" e libera o veículo |
| **Fluxo Alternativo** | 1. Caso o cliente não tenha todos os documentos, o sistema informa quais faltam. |
| **Fluxo de Exceção** | 1. Se os documentos não forem válidos, o sistema notifica a falha e não libera o veículo. |

---

### **UC-04 - Devolução da Locação**

| **Identificação**   | UC-04 - Devolução da Locação                          |
|---------------------|-------------------------------------------------------|
| **Função**          | Processar a devolução do veículo alugado              |
| **Atores**          | Cliente, Funcionário                                  |
| **Pré-condição**    | Veículo alugado e em uso pelo cliente                 |
| **Pós-condição**    | Veículo devolvido e status atualizado no sistema     |
| **Fluxo Principal** | 1. Cliente retorna o veículo<br>2. Funcionário acessa a tela de devolução<br>3. Sistema exibe as informações da reserva<br>4. Funcionário realiza revisão do veículo<br>5. Sistema calcula eventuais cobranças extras (atraso, combustível)<br>6. Funcionário finaliza a devolução e altera o status para "Disponível" ou "Em Manutenção" |
| **Fluxo Alternativo** | 1. Se a data de devolução estiver ultrapassada, o sistema adiciona uma taxa de atraso. |
| **Fluxo de Exceção** | 1. Se o sistema falhar ao atualizar o status, o funcionário deve tentar novamente e, em caso de erro persistente, notificar o suporte. |

---

### **UC-05 - Realizar Login**

| **Identificação**   | UC-05 - Realizar Login                               |
|---------------------|------------------------------------------------------|
| **Função**          | Autenticar o usuário no sistema                      |
| **Atores**          | Funcionário, Cliente, Fornecedor                     |
| **Pré-condição**    | O usuário deve estar cadastrado                      |
| **Pós-condição**    | Sessão válida iniciada e redirecionamento para o dashboard |
| **Fluxo Principal** | 1. Usuário acessa a tela de login<br>2. Insere e-mail e senha<br>3. Sistema valida as credenciais<br>4. Se válidas, sistema cria uma sessão e redireciona para o dashboard |
| **Fluxo Alternativo** | 1. Se o login falhar, o sistema exibe mensagem de erro e permite tentar novamente. |
| **Fluxo de Exceção** | 1. Após 3 tentativas falhas, o sistema bloqueia a conta temporariamente e notifica o usuário. |

---

### **UC-06 - Cadastro**

| **Identificação**   | UC-06 - Cadastro                                     |
|---------------------|------------------------------------------------------|
| **Função**          | Criar uma conta de usuário no sistema                |
| **Atores**          | Fornecedor, Cliente                                  |
| **Pré-condição**    | Usuário não deve estar cadastrado                    |
| **Pós-condição**    | Conta criada e ativada                               |
| **Fluxo Principal** | 1. Usuário acessa a tela de cadastro<br>2. Preenche os dados solicitados (nome, e-mail, senha, documentos)<br>3. Sistema valida o formulário<br>4. Sistema envia e-mail de ativação<br>5. Usuário clica no link de ativação e conta é ativada |
| **Fluxo Alternativo** | 1. Caso o e-mail já esteja cadastrado, o sistema exibe mensagem de erro. |
| **Fluxo de Exceção** | 1. Se o formulário contiver campos incompletos, o sistema solicita que o usuário os preencha antes de tentar novamente. |

---

### **UC-07 - Cadastro de Veículos**

| **Identificação**   | UC-07 - Cadastro de Veículos                         |
|---------------------|------------------------------------------------------|
| **Função**          | Registrar um veículo no sistema para aluguel         |
| **Atores**          | Fornecedor                                           |
| **Pré-condição**    | Fornecedor logado                                    |
| **Pós-condição**    | Veículo cadastrado e disponível para aluguel         |
| **Fluxo Principal** | 1. Fornecedor seleciona a opção de cadastrar veículo<br>2. Sistema exibe formulário para preenchimento<br>3. Fornecedor preenche todos os campos e confirma<br>4. Sistema cadastra o veículo<br>5. Veículo fica disponível para aluguel |
| **Fluxo Alternativo** | 1. Se algum campo não for preenchido, o sistema solicita o preenchimento obrigatório. |
| **Fluxo de Exceção** | 1. Se o sistema falhar ao cadastrar o veículo, uma mensagem de erro será exibida e o formulário será reapresentado. |
