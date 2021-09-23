# Regras de Negócio

| Número | Regra de Negócio    |
| ------ | ------------------- |
| RN1    | Pedidos só serão enviados para transporte mediante o pagamento <br/> efetuado pelo cliente e a validação pelo sistema da Kazotti. |
| RN2    | Pedidos com pagamento não validado ou em caso de falta no <br/> estoque serão cancelados e o cliente será informado por e-mail. |
| RN3    | Dados do pedido do cliente serão compartilhados entre terceiros <br/> para a conclusão do pedido. |
| RN4    | Fornecedor é responsável pela separação e confirmação da <br/> separação do pedido no sistema da Kazotti. |
| RN5    | Transporte do pedido é responsável pela entrega e confirmação da <br/> entrega do pedido no sistema da Kazotti. |

# Realiza Pedido

> Esta seção diz respeito ao caso de uso "Realiza Pedido" da empresa Kazotti e suas especificações.

## Fluxo Principal

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| 1. Cliente informa seu e-mail ou CPF e sua senha para <br/> realizar o login no sistema da Kazotti. | 2. Sistema busca por e-mail ou CPF e verifica se a <br/> senha digitada é a mesma cadastrada. <br/> 3. Sistema exibe a seção inicial da Kazotti, com os <br/> produtos disponíveis.|
| 4. Cliente seleciona os produtos que deseja comprar. | 5. Sistema adiciona os produtos selecionados ao <br/> carrinho de compras. <br/> 6. Sistema reserva os produtos selecionados para a <br/> compra. <br/> 7. Sistema valida e armazena os dados do pedido. <br/> 8. Sistema exibe mensagem solicitando o CEP do <br/> endereço de destino da entrega. |
| 9. Cliente insere o CEP do endereço de destino da <br/> entrega. | 10. Sistema valida, armazena e exibe as informações <br/> do endereço. <br/> 11. Sistema calcula o frete com diferentes opções de <br/> envio. <br/> 12. Sistema exibe opções de envio e solicita que o <br/> cliente escolha uma. |
| 13. Cliente seleciona uma opção de envio. | 14. Sistema valida e armazena os dados do envio. <br/> 15. Sistema exibe opções de pagamento e solicita que <br/> o cliente selecione uma. |
| 16. Cliente seleciona uma opção de pagamento. | 17. Sistema valida e armazena os dados da opção de <br/> pagamento. <br/> 18. Sistema exibe mensagem solicitando o pagamento <br/> do pedido. |
| 19. Cliente realiza o pagamento do pedido. | 20. Sistema valida pagamento e armazena os dados <br/> do pagamento. <br/> 21. Sistema envia um feedback do estado do pedido <br/> para o e-mail do cliente. |


