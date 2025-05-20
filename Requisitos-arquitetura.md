# 📋 Requisitos Não Funcionais — Rastreamento 

| Código | Descrição | Onde se Aplica |
| :--: | --- | --- |
| **RNF01** | **Disponibilidade de 99,99 % (24/7)**<br/>Garantir que o sistema permaneça acessível continuamente. | Funcionalidades cruciais: **Login**, **Busca & Seleção de Veículos**, **Pagamento**, **Cadastro de Veículo** |
| **RNF02** | **Criptografia de dados sensíveis**<br/>Proteger informações confidenciais. | Campos na entidade **`usuario`**: senha, e-mail, telefone, documentos |
| **RNF03** | **Tempo de resposta ≤ 2 s**<br/>Experiência fluida para o usuário. | Ações: **Login**, **Cadastro**, **Busca de Veículos**, **Pagamento**, **Meus Veículos** |
| **RNF04** | **Conformidade com a LGPD**<br/>Coletar & armazenar dados pessoais de forma legal e segura. | Entidades **`usuario`**, **`veiculo`**, **`pagamento`** e comentários em **`avaliacao`** |
| **RNF05** | **Interface intuitiva e agradável**<br/>Facilitar a navegação e reduzir curva de aprendizado. | Módulos: **Cadastro**, **Editar Perfil**, **Veículos Alugados**, **Comentários do Veículo** |
| **RNF06** | **Autenticação segura**<br/>Verificar credenciais de forma robusta. | Funcionalidade **Login** conectada à tabela **`usuario`** |
| **RNF10** | **Logs de auditoria para ações críticas**<br/>Rastrear operações sensíveis para investigação e compliance. | **Cadastrar Veículo**, **Editar Veículo**, **Editar Perfil**, **Pagamento**, **Login** |
| **RNF11** | **Backups diários automáticos**<br/>Evitar perda de dados. | Todas as entidades (**`usuario`**, **`veiculo`**, **`locacao`**, **`pagamento`** etc.) |
| **RNF12** | **Suporte a 100 acessos simultâneos**<br/>Manter performance sob carga. | Acesso concorrente a **locação** e **pagamento**, uso geral do sistema |
| **RNF14** | **Precisão nos cálculos financeiros**<br/>Evitar divergências monetárias. | Entidade **`locacao`** (`valor_previsto`, `valor_total`) e **`pagamento`** |

---

