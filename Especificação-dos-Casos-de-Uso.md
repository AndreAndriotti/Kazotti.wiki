# Realiza Pedido

## Fluxo Principal

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| 1. Cliente informa seu e-mail ou CPF e sua senha para <br/> realizar o login no sistema da Kazotti. | 2. Sistema busca por e-mail ou CPF e verifica se a <br/> senha digitada é a mesma cadastrada. <br/> 3. Sistema exibe a seção inicial da Kazotti, com os <br/> produtos disponíveis.|
| 4. Cliente seleciona os produtos que deseja comprar. | 5. Sistema adiciona os produtos selecionados ao <br/> carrinho de compras. <br/> 6. Sistema reserva os produtos selecionados para a <br/> compra. <br/> 7. Sistema valida e armazena os dados do pedido. <br/> 8. Sistema exibe mensagem solicitando o CEP do <br/> endereço de destino da entrega. |
| 9. Cliente insere o CEP do endereço de destino da <br/> entrega. | 10. Sistema valida, armazena e exibe as informações <br/> do endereço. <br/> 11. Sistema calcula o frete com diferentes opções de <br/> envio. <br/> 12. Sistema exibe opções de envio e solicita que o <br/> cliente escolha uma. |