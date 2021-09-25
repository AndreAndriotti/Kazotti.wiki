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

> Esta seção diz respeito ao caso de uso "Realiza Pedido" da empresa Kazotti e suas especificações.

|     |     |
| --- | --- |
| Identificador      | UC001          |
| Nome               | Realiza Pedido |
| Atores             | Cliente (principal) |
| Sumário            | Permitir o cliente realizar pedidos no sistema da Kazotti |
| Complexidade       | Alta |
| Regras de Negócio  | RN1 e RN2 |
| Pré-condições      | Possuir uma conta cadastrada no sistema da Kazotti |
| Pós-condições      | Pedido registrado no sistema <br/> E-mail enviado com o feedback do pedido |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

***

## Histórico de Revisão

| Data | Versão | Descrição | Autor |
| ---- | ------ | --------- | ----- |
| 23/09/2021 | 1.0 | Especificação do Cenário | André Philipe Andriotti de Moraes |

***

## Fluxo Principal

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| 1. Cliente informa seu e-mail ou CPF e sua senha para <br/> realizar o login no sistema da Kazotti. | 2. Sistema busca por e-mail ou CPF e verifica se a <br/> senha digitada é a mesma cadastrada. <br/> 3. Sistema exibe a seção inicial da Kazotti, com os <br/> produtos disponíveis.|
| 4. Cliente seleciona os produtos que deseja comprar. | 5. Sistema adiciona os produtos selecionados ao <br/> carrinho de compras. <br/> 6. Sistema reserva os produtos selecionados para a <br/> compra. <br/> 7. Sistema valida e armazena os dados do pedido. <br/> 8. Sistema exibe mensagem solicitando o CEP do <br/> endereço de destino da entrega. |
| 9. Cliente insere o CEP do endereço de destino da <br/> entrega. | 10. Sistema valida, armazena e exibe as informações <br/> do endereço. <br/> 11. Sistema calcula o frete com diferentes opções de <br/> envio. <br/> 12. Sistema exibe opções de envio e solicita que o <br/> cliente escolha uma. |
| 13. Cliente seleciona uma opção de envio. | 14. Sistema valida e armazena os dados do envio. <br/> 15. Sistema exibe opções de pagamento e solicita que <br/> o cliente selecione uma. |
| 16. Cliente seleciona uma opção de pagamento. | 17. Sistema valida e armazena os dados da opção de <br/> pagamento. <br/> 18. Sistema exibe mensagem solicitando o pagamento <br/> do pedido. |
| 19. Cliente realiza o pagamento do pedido. | 20. Sistema valida pagamento e armazena os dados <br/> do pagamento. <br/> 21. Sistema envia um feedback do estado do pedido <br/> para o e-mail do cliente. |

***

## Fluxos Alternativos

#### Fluxo Alternativo – Passo 2 – E-mail/CPF não encontrado

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 2. Sistema informa que o e-mail ou CPF ainda não <br/> foi cadastrado no sistema. <br/> 3. Sistema direciona o cliente para a página de <br/> cadastro de seu e-mail no sistema.
| 4. Cliente preenche os dados do cadastro. | 5. Sistema valida e armazena os dados do cadastro. <br/> 6. Sistema continua no passo 3.|

#### Fluxo Alternativo – Passo 2 – Senha inválida (redefinir senha)

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 2. Sistema informa que a senha digitada está <br/> incorreta. <br/> 3. Sistema oferece a opção “Esqueci minha senha” <br/> para a redefinir a senha. |
| 4. Cliente seleciona a opção “Esqueci minha senha”. | 5. Sistema envia um e-mail para o cliente com um <br/> hiperlink para redefinir a senha no sistema. |
| 6. Cliente acessa o hiperlink e digita uma nova senha. | 7. Sistema valida e armazena os dados da conta. <br/> 8. Sistema direciona o cliente para a tela inicial de <br/> login no sistema. <br/> 9. Sistema continua no passo 1. |

#### Fluxo Alternativo – Passo 10 – CEP não encontrado

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 10. Sistema informa que o CEP digitado não foi <br/> encontrado. <br/> 11. Sistema pede para o cliente digitar o CEP do <br/> endereço de destino da entrega novamente. <br/> 12. Sistema continua no passo 4. |

#### Fluxo Alternativo – Passo 20 – Pagamento não validado

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 20.	Sistema informa que o pagamento não foi <br/> devidamente realizado. <br/> 21. Sistema libera os produtos reservados para a <br/> compra. <br/> 22. Sistema envia um feedback do estado do pedido <br/> (cancelado) para o e-mail do cliente. |

***

# Caso de Uso: _Solicita Transporte_

> Esta seção diz respeito ao caso de uso "Solicita Transporte" da empresa Kazotti e suas especificações.

|     |     |
| --- | --- |
| Identificador      | UC002          |
| Nome               | Solicita Transporte |
| Atores             | Kazotti |
| Sumário            | Permitir a inicialização do processo de entrega <br/> por parte da fornecedora e entregadora. |
| Complexidade       | Alta |
| Regras de Negócio  | RN1, RN3, RN4 e RN5 |
| Pré-condições      | Validação do pagamento |
| Pós-condições      | Disponibilidade de estoque  <br/> Disponibilidade da Transportadora |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

***

## Histórico de Revisão

| Data | Versão | Descrição | Autor |
| ---- | ------ | --------- | ----- |
| 24/09/2021 | 1.0 | Especificação do Cenário | Gabriel Kazuiti Aiura |

***

## Fluxo Principal

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| 1. Kazotti recebe os dados do pedido. | 2. Sistema confirma o pagamento  <br/> do pedido e inicia o processo de  <br/> solicitação do transporte <br/> 3. Sistema compartilha dados do <br/> pedido com os fornecedores e transportadores. <br/> 4. Sistema computa método de <br/> transporte escolhido pelo cliente.|
| 5. Kazotti contata o fornecedor para verificar estoque. | 6. Sistema solicita confirmação de <br/> disponibilidade do estoque.|
| 7. Kazotti recebe o feedback de estoque da fornecedora. | 8. Sistema atualiza os dados do estoque. <br/> 9. Sistema solicita separação do pedido |
| 10. Kazotti contata a transportadora <br/> selecionada pelo cliente | 11. Sistema solicita a coleta do pedido <br/> 12. Sistema recebe feedback da transportadora <br/> sobre a entrega do pedido. |
| 13. Kazotti confirma a entrega do pedido. | 14. Sistema envia um comunicado ao cliente  <br/> confirmando a entrega do pedido. |

***

## Fluxos Alternativos


#### Fluxo Alternativo – Passo 5 – Falta de estoque

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| 5. Fornecedor confirma falta de estoque. <br/> | 6. Sistema cancela o pedido. <br/> 7. Sistema contata o cliente relatando o problema <br/> com a disponibilidade do pedido. |


#### Fluxo Alternativo – Passo 10 – Indisponibilidade da Transportadora

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 10. Sistema informa o cliente que o método <br/>de transporte escolhido está indisponível. <br/> 11. Sistema apresenta outras opções de transporte disponíveis. |
| 12. Kazotti contata transportadora diferente | 13. Sistema solicita coleta do pedido. |

#### Fluxo Alternativo – Passo 13 – Falha ao entregar o pedido (ausência do cliente)

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 13. Sistema informa o cliente que a transportadora não  <br/> conseguiu entrar em contato com o cliente <br/> motivo: ausência do cliente. |
| 14. Kazotti combina nova data de entrega do pedido | 15. Sistema informa o cliente sobre previsão de entrega <br/> 16. Sistema informa a transportadora sobre nova data de entrega. |

#### Fluxo Alternativo – Passo 13 – Falha ao entregar o pedido(dados do cliente incorretos)

| Ações do Ator                                            | Ações do Sistema                                         |
| -------------------------------------------------------- | -------------------------------------------------------- |
| | 13. Sistema informa o cliente sobre problemas <br/> na entrega motivo: o local de entrega <br/> do pedido está incorreto <br/> 14. Sistema solicita correção nos dados do cliente. |
| 15. Kazotti atualiza dados do pedido e <br/> reenvia para transportadora  | 16. Sistema informa Cliente sobre previsão de entrega.|
