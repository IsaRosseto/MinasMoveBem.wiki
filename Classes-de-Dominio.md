### **Classes e Relacionamentos**

#### **Usuário**
- **Descrição**: Armazena dados básicos de identificação e contato.
  - **Atributos**: ID, nome, email, senha, telefone, endereço, data de cadastro.
  - **Relacionamentos**: Relaciona-se com Cliente, Fornecedor e Funcionário.

#### **Cliente**
- **Descrição**: Herda de Usuário. Armazena dados específicos do cliente.
  - **Atributos**: CNH (número, validade), dados de pagamento.
  - **Relacionamentos**: Relaciona-se com Locação, Avaliação.

#### **Fornecedor**
- **Descrição**: Herda de Usuário. Armazena dados específicos do fornecedor.
  - **Atributos**: CNPJ/CPF.
  - **Relacionamentos**: Relaciona-se com Veículo (cadastra seus veículos para aluguel).

#### **Funcionário**
- **Descrição**: Herda de Usuário. Armazena dados específicos do funcionário.
  - **Atributos**: Matrícula.
  - **Relacionamentos**: Relaciona-se com Revisão (realiza manutenções), Locação (gerencia processos de aluguel).

#### **Veículo**
- **Descrição**: Armazena detalhes do veículo.
  - **Atributos**: ID, placa, Renavam, chassi, modelo, marca, ano, cor, km, valor diária, descrição, fotos, data de cadastro.
  - **Relacionamentos**: Relaciona-se com Fornecedor, Categoria Veículo, Status Veículo, Locação, Revisão, Avaliação.

#### **Categoria Veículo**
- **Descrição**: Armazena categorias de veículos.
  - **Atributos**: ID, nome, descrição da categoria.
  - **Relacionamentos**: Relaciona-se com Veículo.

#### **Status Veículo**
- **Descrição**: Armazena os status dos veículos.
  - **Atributos**: ID, nome do status.
  - **Relacionamentos**: Relaciona-se com Veículo.

#### **Locação**
- **Descrição**: Armazena os detalhes de aluguel de veículos.
  - **Atributos**: Dados do aluguel.
  - **Relacionamentos**: Relaciona-se com Cliente, Veículo, Pagamento, Funcionário, Avaliação.

#### **Pagamento**
- **Descrição**: Armazena informações sobre o pagamento da locação.
  - **Atributos**: ID, data/hora, valor, forma de pagamento, status do pagamento.
  - **Relacionamentos**: Relaciona-se com Locação.

#### **Revisão**
- **Descrição**: Armazena detalhes sobre a revisão e manutenção do veículo.
  - **Atributos**: ID, data/hora, tipo, descrição, custo.
  - **Relacionamentos**: Relaciona-se com Veículo, Funcionário.

#### **Avaliação**
- **Descrição**: Armazena as avaliações feitas pelos clientes sobre os veículos.
  - **Atributos**: ID, nota, comentário, data/hora.
  - **Relacionamentos**: Relaciona-se com Cliente, Veículo, Locação.
