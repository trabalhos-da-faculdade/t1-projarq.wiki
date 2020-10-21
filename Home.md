[`Home`](Home)|[Requisitos](Requisitos-do-sistema)|[Restrições Arquiteturais](Restrições-Arquiteturais)|[Visão de Caso de Uso](Visão-de-Casos-de-Uso)|[Visão de Implantação](Visão-de-Implantação)|[Visão Lógica](Visão-Lógica)
|---|---|---|---|---|---|

---

# Introdução

Esse documento fornece uma visão arquitetural abrangente do sistema de e-commerce proposto pelo trabalho. 

O objetivo deste documento é **capturar** e **comunicar** as decisões arquiteturais significativas que foram tomadas em relação ao sistema. O documento adota uma estrutura de uma arquitetura cliente-servidor.

* Essa arquitetura processa as informaçõe*s em diferentes **módulos**, ou em **processos distintos**. 
* Um processo principal é responsável pela **manutenção** da informação provida pelos servidores.
* O outro processo é responsável pela **obtenção de dados** fornecida pelos clientes.

A escolha da Arquitetura Cliente-Servidor se deu pela vantagem e organização de ter recursos centralizados, que são representados pelos: 

* `Servidor` como o centro da rede, ele **gerência recursos comuns a todos os clientes** mantendo o sistema sem redundâncias ou contradições. Além disso esse é considerado um sistema arquitetural seguro, já que as entradas e requisições ao servidor são limitadas, assim é possível adicionar ou remover clientes sem interferência no desempenho. Assim melhorando a performance para atender melhor os requisitos não funcionais referente a desempenho.

* `Cliente` vai **enviar os dados ao Servidor**, onde eles vão ser recebidos e armazenados dentro do Servidor, onde os dados vão ser lidos e tratados dependendo do pedido requerido pelo usuário.

---
