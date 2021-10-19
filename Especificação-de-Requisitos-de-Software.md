# Regras de Negócio

| Número | Regra de Negócio    |
| ------ | ------------------- |
| RN1    | Pedidos só serão enviados para transporte mediante o pagamento <br/> efetuado pelo cliente e a validação pelo sistema da Kazotti. |
| RN2    | Pedidos com pagamento não validado ou em caso de falta no <br/> estoque serão cancelados e o cliente será informado por e-mail. |
| RN3    | Dados do pedido do cliente serão compartilhados entre terceiros <br/> para a conclusão do pedido. |
| RN4    | Fornecedor é responsável pela separação e confirmação da <br/> separação do pedido no sistema da Kazotti. |
| RN5    | Transporte do pedido é responsável pela entrega e confirmação da <br/> entrega do pedido no sistema da Kazotti. |

***

# Caso de Uso: _Realiza Pedido_

## Histórico de Revisão

| Data | Versão | Descrição | Autor |
| ---- | ------ | --------- | ----- |
| 23/09/2021 | 1.0 | Especificação do Cenário | André Philipe Andriotti de Moraes |

***

> Esta seção diz respeito ao caso de uso "Realiza Pedido" da empresa Kazotti e suas especificações.

|     |     |
| --- | --- |
| Identificador      | UC001          |
| Nome               | Realiza Pedido |
| Atores             | Cliente (principal) |
| Sumário            | Permitir o cliente realizar pedidos no sistema da Kazotti |
| Complexidade       | Alta |
| Regras de Negócio  | RN1 e RN2 |
| Pré-condições      | Possuir uma conta cadastrada no sistema <br/> Cliente autenticado no sistema |
| Pós-condições      | Pedido registrado no sistema <br/> E-mail enviado com o feedback do pedido |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

***

## Fluxo Principal

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| 1. Cliente seleciona os produtos que deseja comprar. | 2. Sistema adiciona os produtos selecionados ao <br/> carrinho de compras. <br/> 3. Sistema reserva os produtos selecionados para a <br/> compra. <br/> 4. Sistema valida e armazena os dados do pedido. <br/> 5. Sistema exibe mensagem solicitando o CEP do <br/> endereço de destino da entrega. |
| 6. Cliente insere o CEP do endereço de destino da <br/> entrega. | 7. Sistema valida, armazena e exibe as informações <br/> do endereço. <br/> 8. Sistema calcula o frete com diferentes opções de <br/> envio. <br/> 9. Sistema exibe opções de envio e solicita que o <br/> cliente escolha uma. |
| 10. Cliente seleciona uma opção de envio. | 11. Sistema valida e armazena os dados do envio. <br/> 12. Sistema exibe opções de pagamento e solicita que <br/> o cliente selecione uma. |
| 13. Cliente seleciona uma opção de pagamento. | 14. Sistema valida e armazena os dados da opção de <br/> pagamento. <br/> 15. Sistema exibe mensagem solicitando o pagamento <br/> do pedido. |
| 16. Cliente realiza o pagamento do pedido. | 17. Sistema valida pagamento e armazena os dados <br/> do pagamento. <br/> 18. Sistema atualiza o estado do pedido como <br/> "Pendente" até que o fornecedor confirme o pedido. <br/> 19. Sistema envia um feedback do estado do pedido <br/> para o e-mail do cliente. |

***

## Fluxos Alternativos

#### Fluxo Alternativo – Passo 6 – Cliente deseja adicionar outros produtos ao pedido

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| 6. Cliente seleciona a opção "Adicionar mais <br/> produtos ao carrinho". | 7. Sistema retorna à página inicial da Kazotti. <br/> 8. Sistema continua no passo 1. |

#### Fluxo Alternativo – Passo 7 – CEP não encontrado

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 7. Sistema informa que o CEP digitado não foi <br/> encontrado. <br/> 8. Sistema pede para o cliente digitar o CEP do <br/> endereço de destino da entrega novamente. <br/> 9. Sistema continua no passo 6. |

#### Fluxo Alternativo – Passo 17 – Pagamento não validado

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 17.	Sistema informa que o pagamento não foi <br/> devidamente realizado. <br/> 18. Sistema libera os produtos reservados para a <br/> compra. <br/> 19. Sistema envia um feedback do estado do pedido <br/> (cancelado) para o e-mail do cliente. |

***

# Caso de Uso: _Solicita Transporte_

## Histórico de Revisão

| Data | Versão | Descrição | Autor |
| ---- | ------ | --------- | ----- |
| 24/09/2021 | 1.0 | Especificação do Cenário | Gabriel Kazuiti Aiura |

***

> Esta seção diz respeito ao caso de uso "Solicita Transporte" da empresa Kazotti e suas especificações.

|     |     |
| --- | --- |
| Identificador      | UC002          |
| Nome               | Solicita Transporte |
| Atores             | Kazotti |
| Sumário            | Permitir a inicialização do processo de entrega <br/> por parte da transportadora. |
| Complexidade       | Alta |
| Regras de Negócio  | RN1, RN3, RN4 e RN5 |
| Pré-condições      | Validação do pagamento, confirmação da Disponibilidade de estoque |
| Pós-condições      | Disponibilidade da Transportadora |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

***

## Fluxo Principal

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
|  | 1. Sistema confirma o pagamento  <br/> do pedido e inicia o processo de  <br/> confirmação do estoque|
| 2. Funcionário Kazotti contata o fornecedor para verificar estoque. | 3. Sistema compartilha dados do <br/> pedido com o fornecedor.<br/> 4. Sistema solicita confirmação de <br/> disponibilidade do estoque.|
| 5. Funcionário Kazotti recebe o feedback de estoque da fornecedora. | 6. Sistema atualiza os dados do estoque. <br/> 7. Sistema solicita separação do pedido <br/> 8. Sistema computa método de <br/> transporte escolhido pelo cliente.|
| 9. Funcionário Kazotti contata a transportadora <br/> selecionada pelo cliente | 10. Sistema solicita a coleta do pedido <br/> 11. Sistema recebe feedback da transportadora <br/> sobre a entrega do pedido. |
| 12. Funcionário Kazotti confirma a entrega do pedido. | 13. Sistema envia um comunicado ao cliente  <br/> confirmando a entrega do pedido. |

***

## Fluxos Alternativos


#### Fluxo Alternativo – Passo 5 – Falta de estoque

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| 5. Fornecedor confirma falta de estoque. <br/> | 6. Sistema cancela o pedido. <br/> 7. Sistema contata o cliente relatando o problema <br/> com a disponibilidade do pedido. |


#### Fluxo Alternativo – Passo 9 – Indisponibilidade da Transportadora

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 9. Sistema informa o cliente que o método <br/>de transporte escolhido está indisponível. <br/> 10. Sistema apresenta outras opções de transporte disponíveis. |
| 11. Funcionário Kazotti contata transportadora diferente | 12. Sistema solicita coleta do pedido. |

#### Fluxo Alternativo – Passo 12 – Falha ao entregar o pedido (ausência do cliente)

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 12. Sistema informa o cliente que a transportadora não  <br/> conseguiu entrar em contato com o cliente <br/> motivo: ausência do cliente. |
| 13. Funcionário Kazotti combina nova data de entrega do pedido | 14. Sistema informa o cliente sobre previsão de entrega <br/> 15. Sistema informa a transportadora sobre nova data de entrega. |

#### Fluxo Alternativo – Passo 12 – Falha ao entregar o pedido(dados do cliente incorretos)

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 12. Sistema informa o cliente sobre problemas <br/> na entrega motivo: o local de entrega <br/> do pedido está incorreto <br/> 13. Sistema solicita correção nos dados do cliente. |
| 14. Funcionário Kazotti atualiza dados do pedido e <br/> reenvia para transportadora  | 15. Sistema informa Cliente sobre previsão de entrega.|
