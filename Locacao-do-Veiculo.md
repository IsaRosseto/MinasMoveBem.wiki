# Processo 3 – Locação do Veículo

![image](https://github.com/user-attachments/assets/5cb38bd1-9da0-4892-be34-620b2d321205)


| **Nome da Tarefa**                       | Vai à locadora                                      |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Dados do cliente                                    |
| **Detalhamento do passo a passo da tarefa** | - Cliente vai até a locadora e apresenta os documentos para o funcionário |
| **Dados de saída**                       | Documentos                                          |

---

| **Nome da Tarefa**                       | Verifica a documentação                             |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Documentos                                          |
| **Detalhamento do passo a passo da tarefa** | - Funcionário envia os documentos para o sistema para confirmar |
| **Dados de saída**                       | Documentos                                          |

---

| **Nome da Tarefa**                       | Compara os dados e informa o modelo do veículo      |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Documentos                                          |
| **Detalhamento do passo a passo da tarefa** | - Sistema confirma os dados<br>- Informa ao funcionário qual modelo de veículo deve ser retirado |
| **Dados de saída**                       | Confirmação dos dados e modelo do veículo           |

---

| **Nome da Tarefa**                       | Verificação e liberação do veículo                  |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Confirmação dos dados e modelo de veículo           |
| **Detalhamento do passo a passo da tarefa** | - Funcionário faz uma vistoria no veículo<br>- Libera para o cliente<br>- Informa ao sistema que foi retirado |
| **Dados de saída**                       | Veículo e informação de que foi retirado            |

---

| **Nome da Tarefa**                       | Retira o veículo                                    |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Veículo                                             |
| **Detalhamento do passo a passo da tarefa** | - Retira o veículo e usa até o dia combinado        |
| **Dados de saída**                       | —                                                   |

---

| **Nome da Tarefa**                       | Atualiza Status (Retirado)                          |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Informação de que foi retirado                      |
| **Detalhamento do passo a passo da tarefa** | - Sistema entende que o veículo está fora da locadora |
| **Dados de saída**                       | —                                                   |
