## Factory
 Esse padrão foi usado para a implementação de diferentes métodos de pagamento, como Boleto Bancário, PayPal e cartões de crédito ou débito. Foram implementadas 3 interfaces distintas, sendo elas:
* CartaoInterface: gerencia o comportamento que os objetos do tipo Cartao devem seguir. 
* MetodoPagamentoInterface: gerencia o comportamento que um objeto do tipo Pagamento deve seguir.
* TipoPagamento: gerencia o comportamento que objetos do tipo PayPal e BoletoBancario devem seguir.

Além disso, foram implementados mais 4 classes, as quais implementam suas respectivas interfaces:
* Pagamento: essa classe implementa a interface MetodoPagamentoInterface e possui o método criaPagamento(). Esse método recebe um valor(opcao) e dependendo do valor escolhido cria um objeto BoletoBancario, Cartao ou PayPal.
* As classes PayPal e BoletoBancario implementam um método chamado exibInfo() seguindo a sua interface TipoPagamento e extendendo um objeto da classe Pagamento.
* A classe Cartao extende Pagamento e implementa a interface CartaoInterface. Essa classe possui 2 métodos principais, o de exibição de informação chamado exibirInfo() e tipoCartao(). O método tipoCartao() serve para diferenciar se o cartao pré-cadastrado pelo cliente é do tipo débito ou crédito.

Dentro da classe Produto(já existente no projeto antes de adicionarmos os padrões) possui o método metodoPagamento() para chamar um objeto do tipo Pagamento, passando um valor(opção) como parâmetro.

## Observer
Este padrão de projeto foi utilizado para notificar a lista de ecommerces, que algum ecommerce teve seus pedidos atualizados no banco de dados. Então sempre que o usuário faz um pedido em algum ecommerce, ao ecommerce adicionar em seu banco de dados este pedido, o sistema é notificado e adiciona o novo pedido na sua lista. Para isso criamos duas classes:
1. EcommerceObservable, que possui apenas o atributo "ArrayList\<ListaEcommerceObserver\> observers", o construtor, os métodos de adicionar e remover um observer na lista de observers e um método notifiyObservers() que itera pela lista de obervers acionando o update() de cada um. Esta nova classe é herdada pela classe Ecommerce, onde chamamos o método notifyObservers() em addPedidosToDatabase().
2. ListaEcommerceObserver é a nossa lista que armazena todos os ecommerces cadastrados pelo usuário, ela é adicionada como observer em todos os Ecommerces e atualizada pelo método update() quando o notifyObservers() é chamado no addPedidosToDatabase().

## Singleton
O objetivo da implementação deste padrão foi garantir que apenas um objeto da classe Cliente fosse instanciado. Para isso, a classe Cliente teve as seguintes mudanças:

* O metodo construtor da classe foi mudado de publico para private, e foi retirado seus parametros, assim, em vez das informações do cliente forem passadas já chamando o construtor da classe, elas serão inseridas chamando os metodos setters da classse;
* Um novo metodo public chamado getInstance que retorna um objetivo tipo cliente, que serve para garantir que o objeto Cliente quando chamado, seja instancia apenas uma vez. Dessa forma, o metodo cofere se um objeto Cliente já foi criado, se for o caso, ele retorna esse objeto que foi criado, se não, ele cria um novo objeto e o retorna.

Dessa forma, para criar um objeto do tipo Cliente, em vez de chamar o construtor, se deve chamar o getInstance, que garantirá que ele seja instanciado apenas uma vez.