# Introdução

Esse documento fornece uma visão arquitetural abrangente do sistema de e-commerce proposto pelo trabalho. O objetivo deste documento é capturara e comunicar as decisões arquiteturais significativas que foram tomadas em relação ao sistema. O documento adota uma estrutura de uma arquitetura cliente-servidor.

Essa arquitetura que processa as informações em diferentes módulos, ou em processos distintos. Um processo principal é responsável pela manutenção da informação provida pelos servidores, e outro processo pela obtenção de dados fornecida pelos clientes.

A escolha dessa arquitetura se deu pela vantagem e organização de ter recursos centralizados, que são representados pelo servidor como o centro da rede, ele gerencia recursos comuns a todos os clientes mantendo o sistema sem redundâncias ou contradições. Além disso esse é considerado um sistema arquitetural seguro, já que as entradas e requisições ao servidor são limitadas, assim é possível adicionar ou remover clientes sem interferência no desempenho.
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fpt.wikipedia.org%2Fwiki%2FModelo_cliente%25E2%2580%2593servidor&psig=AOvVaw2FoBsdVyXrCLLtOeiIlits&ust=1603234491489000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCMiBz4bgwewCFQAAAAAdAAAAABAD)
