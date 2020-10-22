[Voltar](Home)
|---|

# Visão Lógica do Projeto

Usando da arquitetura escolhida o **Sistema de Classes** e **Interfaces** foi dividido em dois:

* O Primeiro sendo representante do cliente:
Ele é responsável por mandar pedidos aos servidores, e assim esperar receber alguma resposta, utilizando recursos de rede.

* O Segundo representando o servidor e suas classes:
O servidor espera por pedidos do cliente, com a intenção de atende-los e respondendo com os dados solicitados. É a estruturação do sistema.

### Interfaces do Sistema

<img src="images/deploy.png" width="200">

---

### Sistema de Classes

<img src="images/degram.png" width="200">

# Gerenciador de E-commerce Cliente-Servidor

---

### Estrutura do Projeto

```text
ecommerce/
    | ⮕ src/
    |     | ⮕ main/
    |            | ⮕ java/s
    |                   | ⮕ projarq/
    |                           | ⮕ cliente/
    |                           |       | ⮕ Client.java
    |                           |       
    |                           |
    |                           | ⮕ servidor/
    |                           |       | ⮕ Cliente.java
    |                           |       | ⮕ Database.java
    |                           |       | ⮕ database.json
    |                           |       | ⮕ Ecommerce.java
    |                           |       | ⮕ Main.java
    |                           |       | ⮕ Pedido.java
    |                           |       | ⮕ Produto.java
    |                           |       | ⮕ Server.java
    |                           |
    |                           | ⮕ compile.sh
    |
    | ⮕ target/   
    | ⮕ client.sh
    | ⮕ pom.xml
    | ⮕ server.sh
```

**Arquivos Importantes**

* Unicode arrow: `2b95`
* Unicode check: `2705`
* Unicode x: `274C`

Nome do Arquivo|Para que serve|Linguagem|Status|Atualizado
|---|---|---|---|---|
**server.sh**|Serve para iniciar o Servidor(Linux)|Shell Script|✅|21/10
**pom.xml**|Arquivo de informações do Maven|XML|✅|21/10
**client.sh**|Serve para iniciar um Cliente(Linux)|Shell Script|✅|21/10
**src/compile.sh**|Arquivo para compilar todos os Arquivos .java|Shell Script|✅|21/10
**servidor/Produto.java**|Classe dos Objetos Produto|Java|✅|21/10
**servidor/Pedido.java**|Classe dos Objetos Pedido|Java|✅|21/10
**servidor/Ecommerce.java**|Classe dos Objetos Ecommerce|Java|✅|21/10
**servidor/Database.java**|Classe de Acesso ao JSON dos E-commerces cadastrados|Java|❌|21/10
**servidor/database.json**|Banco de Dados simples com informações dos E-commerces cadastrados|JSON|✅|21/10
**servidor/Server.java**|Servidor do Gerenciador de E-commerces|Java|✅|21/10
**servidor/Cliente.java**|Classe dos Objetos Cliente|Java|✅|21/10
**cliente/Client.java**|Criador de Clientes para acessarem o Servidor|Java|✅|21/10
**servidor/Main.java**|Iniciador dos Processos definidos(_DISABLED_)|Java|❌|21/10

