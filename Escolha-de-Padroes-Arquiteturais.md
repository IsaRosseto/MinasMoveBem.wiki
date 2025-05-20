## 🏛️ Arquitetura em 3 Camadas

> **Definição**  
> A arquitetura **três camadas** organiza a aplicação em **Camada de Apresentação**, **Camada de Negócio** e **Camada de Dados**.  
> Isso garante que:
>
> 1. Cada camada possa ser **substituída** sem afetar o restante do sistema.  
> 2. **Atualizações** ou correções de defeitos sejam feitas isoladamente (ex.: mudar a interface sem tocar no banco).  

---

### 1️⃣ Camada de Apresentação *(GUI)*  
Interface gráfica que **dialoga diretamente com o usuário**.  
É aqui que nascem as requisições – consultas, envios de formulários, uploads etc.

---

### 2️⃣ Camada de Negócio *(Lógica / Regras)*  
Reúne **todas as regras de negócio** da aplicação.  
Sem interface própria, seus dados são **voláteis**; para persistir algo, delega à próxima camada.

---

### 3️⃣ Camada de Dados *(Persistência)*  
Responsável por:

- **Repositório** das informações (banco de dados, arquivos, objetos).  
- **Classes e métodos** que executam consultas, inserts, updates.  

Alterações no banco **afetariam apenas** esta camada; as demais continuam intactas.

---

> **Resumo visual**

```mermaid
graph LR
  subgraph Apresentação
    A[GUI / Frontend]
  end
  subgraph Negócio
    B[Regras de Negócio]
  end
  subgraph Dados
    C[(Banco de Dados)]
  end
  A -- requisições --> B
  B -- persistência --> C
