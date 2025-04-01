# Processo 1 – Aluguel de Veículo

![image](https://github.com/user-attachments/assets/0241f289-c382-4ced-9be8-102177f04522)


| **Nome da Tarefa**                       | Informa os dados de locação                         |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Data, hora e local                                  |
| **Detalhamento do passo a passo da tarefa** | - O cliente seleciona a data, hora e local<br>- Envia para o sistema |
| **Dados de saída**                       | Data, hora e local                                  |

---

| **Nome da Tarefa**                       | Confere a disponibilidade dos veículos              |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Data, hora e local                                  |
| **Detalhamento do passo a passo da tarefa** | - O sistema verifica os veículos disponíveis<br>- Envia para o cliente |
| **Dados de saída**                       | Modelos de veículos                                 |

---

| **Nome da Tarefa**                       | Seleciona o modelo de veículo disponível            |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Modelos disponíveis                                 |
| **Detalhamento do passo a passo da tarefa** | - O cliente seleciona o modelo de veículo, juntamente com o valor<br>- Envia para o sistema |
| **Dados de saída**                       | Modelo do veículo                                   |

---

| **Nome da Tarefa**                       | Guarda os dados e reserva o veículo                 |
|------------------------------------------|-----------------------------------------------------|
| **Dados de entrada**                     | Modelo do veículo e dados do cliente                |
| **Detalhamento do passo a passo da tarefa** | - Sistema recebe os dados do cliente juntamente com as informações de locação do veículo<br>- Faz a reserva no sistema<br>- Manda o valor total para emitir a forma de pagamento |
| **Dados de saída**                       | Valor total da locação                              |
