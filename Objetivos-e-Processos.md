# Objetivos:

## Descrição

A empresa Kazotti é responsável pela venda e entrega de produtos do Universo Geek. <br/>
Nosso estoque conta com diversos fornecedores, proporcionando assim uma variedade de itens, desde action figures a livros de ficção científica!

***

## Fronteiras

As interações realizadas pela Kazotti estarão centradas na comunicação entre loja virtual e: 

* Cliente
* Fornecedor
* Transporte

***

## Atividades

### ~ Loja Virtual:

1. Encaminhamento de dados do pedidos ao fornecedor/transporte
2. Gerenciamento de dados do pedido/cliente
3. Gerenciamento de opções de envio
4. Validação de pagamento
5. Controle de estoque

### ~ Cliente:

1. Acesso aos produtos da loja virtual
2. Solicitação/Pagamento de itens
3. Seleção de opção de envio
4. Recepção dos itens solicitados

### ~ Fornecedor:

1. Produção/Armazenamento de produtos
2. Disponibilização de produtos para transporte

### ~ Transporte:

1. Coleta de produtos do fornecedor
2. Entrega dos itens solicitados

***

## Diagrama de Atividades

![~ imagem do diagrama de atividades ~](https://github.com/AndreAndriotti/Kazotti/blob/main/Kazotti_DiagramaDeAtividades.png)

***

## Diagrama de Casos de Uso

![~ imagem do diagrama de casos de uso ~](https://github.com/AndreAndriotti/Kazotti/blob/main/Kazotti_DiagramaDeCasosDeUso.png)

***

## Dicionário do Diagrama de Casos de Uso

### ~ Atores:

* _**Cliente:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Solicita o pedido que deseja e o método de entrega por meio da loja virtual, acompanha o estado do seu pedido (confirmado, cancelado, encaminhando, entregue), por fim recebe o pedido.

* _**Kazotti:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Recebe os dados do pedido, calculando o frete a partir do método de entrega selecionado pelo cliente, valida o pagamento para que possa solicitar o encaminhamento do pedido. Por fim, este confirma caso a entrega tenha sido realizada com sucesso ou o pedido tenha sido cancelado. Além disso, atualiza o estoque ao receber o feedback do fornecedor.

* _**Fornecedor:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Recebe os dados do pedido, verificando assim a disponibilidade do pedido no estoque. Em casos positivos, disponibiliza o pedido para a transportadora e envia um feedback para a Kazotti informando o estado do estoque; já em casos negativos, envia um feedback solicitando o cancelamento do pedido.

### ~ Casos de Uso:

* _**Realiza pedido:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
O cliente seleciona os produtos disponíveis na loja virtual, escolhe a opção de envio desejada e efetua o pagamento do pedido.

* _**Valida pagamento:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
A Kazotti verifica se o pagamento foi devidamente efetuado e retorna um feedback para o cliente.

* _**Solicita transporte:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
A Kazotti, após validar o pagamento, solicita o transporte escolhido pelo cliente, fornecendo os dados do pedido para o fornecedor e o respectivo transporte.

* _**Gerencia estoque:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
A Kazotti, por meio do fornecedor, realiza a verificação e atualização do pedido no estoque, gerenciando assim a saída e a entrada de produtos.

* _**Confirma separação do pedido:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
O fornecedor, após verificar se o pedido se encontra no estoque, separa o pedido para transporte e confirma a separação na kazotti.

***

## Diagrama de Classes

![~ imagem do diagrama de classes ~](https://github.com/AndreAndriotti/Kazotti/blob/main/Kazotti_DiagramaDeClasses1.png)

***

### Caso de Uso: _Realiza Pedido_

![~ imagem do diagrama de classes ~](https://github.com/AndreAndriotti/Kazotti/blob/main/Kazotti_DiagramaDeClasses2.png)

***

## Dicionário do Diagrama de Classes

### ~ Classes:

* _**Cliente:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Atributos: Usuário, E-mail e Senha. <br/> 
&nbsp;&nbsp;&nbsp;&nbsp;
Funções: Realiza pedidos.

* _**Fornecedor:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Atributos: Nome e Tipo de produto. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Funções: Produz produtos e Contém estoque.

* _**Transporte:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Atributos: Comissão e Tempo de entrega. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Funções: Entrega pedidos. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Generalizações: Transportadora, Uber e Correio.

* _**Pedido:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Atributos: Código, Valor e Estado. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Funções: Possui produtos, Solicita pagamento, É Realizado pelo cliente e É Entregue pelo transporte.

* _**Produto:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Atributos: Marca, Quantidade e Valor Unitário. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Funções: É Possuído pelo pedido, É Produzido pelo fornecedor e É Armazenado pelo estoque.

* _**ItemDoPedido:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Atributos: Quantidade e Estado. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Funções: Classe associativa entre pedido e produto.

* _**Pagamento:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Atributos: Valor e Estado. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Funções: É Solicitado pelo pedido. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Generalizações: Boleto, CartãoCrédito, CartãoDébito, Dinheiro e PIX.

* _**Estoque:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Atributos: Não possui atributos. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
Funções: Armazena produtos e É Contido pelo fornecedor. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;

***

## Diagrama de Sequência

### Caso de Uso: _Realiza Pedido_

![imagem do diagrama de sequência](https://github.com/AndreAndriotti/Kazotti/blob/main/Kazotti_DiagramaDeSequ%C3%AAncia1.png)

![imagem do diagrama de sequência](https://github.com/AndreAndriotti/Kazotti/blob/main/Kazotti_DiagramaDeSequ%C3%AAncia2.png)

***

### Caso de Uso: _Solicita Transporte_

![imagem do diagrama de sequência](https://github.com/AndreAndriotti/Kazotti/blob/main/diagramaSequencial_SolicitaTransporte.jpg)

![imagem do diagrama de sequência](https://github.com/AndreAndriotti/Kazotti/blob/main/diagramSequencialDetalhado.jpg)
