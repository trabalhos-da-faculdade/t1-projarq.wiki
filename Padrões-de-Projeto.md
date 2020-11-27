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