# 1° processo: Aluguel de veículo

![image](https://github.com/user-attachments/assets/3a9a72c6-2276-47d5-930f-ad2efd32682e)

# Processos de Negócio

## Etapas para Locação de Veículo

| Nome da Tarefa                        | Informa os dados de locação                        |
|--------------------------------------|----------------------------------------------------|
| **Dados de entrada**                 | Data, hora e local                                 |
| **Detalhamento do passo a passo**    | - O cliente seleciona a data, hora e local         |
|                                      | - Envia para o sistema                             |
| **Dados de saída**                   | Data, hora e local                                 |

---

| Nome da Tarefa                        | Confere a disponibilidade dos veículos             |
|--------------------------------------|----------------------------------------------------|
| **Dados de entrada**                 | Data, hora e local                                 |
| **Detalhamento do passo a passo**    | - O sistema verifica os veículos disponíveis       |
|                                      | - Envia para o cliente                             |
| **Dados de saída**                   | Modelos de veículos                                |

---

| Nome da Tarefa                        | Seleciona o modelo de veículo disponível           |
|--------------------------------------|----------------------------------------------------|
| **Dados de entrada**                 | Modelos disponíveis                                |
| **Detalhamento do passo a passo**    | - O cliente seleciona o modelo de veículo, junto com o valor |
|                                      | - Envia para o sistema                             |
| **Dados de saída**                   | Modelo do veículo                                  |

---

| Nome da Tarefa                        | Guarda os dados e reserva o veículo                |
|--------------------------------------|----------------------------------------------------|
| **Dados de entrada**                 | Modelo do veículo e dados do cliente               |
| **Detalhamento do passo a passo**    | - Sistema recebe os dados do cliente juntamente com as informações de locação do veículo |
|                                      | - Faz a reserva no sistema                         |
|                                      | - Manda o valor total para emitir a forma de pagamento |
