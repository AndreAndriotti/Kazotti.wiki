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

## Fluxo de Atividades

![~ imagem do fluxo de atividades ~](https://github.com/AndreAndriotti/Kazotti/blob/main/Kazotti_FluxoDeAtividades.png)

***

## Fluxo de Casos de Uso

![~ imagem do fluxo de casos de uso ~](https://github.com/AndreAndriotti/Kazotti/blob/main/Kazotti_FluxoDeCasosDeUso.png)

***

## Dicionário dos Casos de Uso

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

* _**Confirma entrega do pedido:**_ <br/>
&nbsp;&nbsp;&nbsp;&nbsp;
O transporte coleta o pedido, separado pelo fornecedor, realiza a entrega do pedido ao cliente e confirma a entrega na kazotti.
