<img src="https://github.com/patrickperson/EloFix/blob/main/Diagrama%20de%20Classes_v16.PNG" width="1000">


***


## Dicionário do Diagrama de Classes

### _Empresa_

A Classe Empresa é a classe-mãe abstrata dos atores do sistema (Empresa Contratada e Empresa Contratante)

| Atributos | Descrição |
| -------- | ------- | 
| CNPJ | Cadastro Nacional da Pessoa Jurídica - Número de Identificação da Empresa |
| Razão Social | Nome jurídico, o qual vai nos contratos e documentos oficiais do negócio |
| Ramo de Atuação | Segmento do mercado no qual a empresa está inserida |
| Endereço | Local onde se encontra a Empresa |

<br>

### _Empresa Contratante_

Classe-filha da Classe Empresa, portanto herda seus atributos.
<br>
Possui as funções gera_solicitacao(preco, data, descricao, localidade) e agrega_dados(decricao, faixa de preco, limite).

<br>

### _Empresa Candidata_

Classe-filha da Classe Empresa, portanto herda seus atributos.

<br>

### _Empresa Contratada_

Classe-filha da Classe Empresa Candidata, Gerada através da Seleção realizada pela Empresa Contratante, herdando os atributos de sua Classe-mãe.

<br>

### _Solicitação de Serviço de Manutenção_

Quando a Empresa Contratante deseja adquirir um Serviço de Manutenção, a Classe Solicitação de Manutenção é gerada, guardando as informações necessárias para a realização do Serviço.

| Atributos | Descrição |
| -------- | ------- | 
| Localidade da Empresa | Local onde a empresa se encontra |
| Data limite de execução do pedido | Data máxima para que a Empresa Contratada realize o serviço |
| Descrição da atividade | Informação de qual será a atividade de manutenção a ser realizada |
| ID | Número de Identificação da Solicitação |
| Faixa de Preço | Valor proposto para a realização do Serviço de Manutenção | 

Possui as funções get_lista_solicitacoes(), get_servico_especifico(), acessa_solicitacao(), get_solicitacoes() e get_servico().

<br>

### _Serviço de Manutenção_

A Classe Atividade Manutenção guarda a informação de Status do serviço de manutenção.

| Atributos | Descrição |
| -------- | ------- | 
| Status | Mostra em qual etapa do processo de manutenção a Empresa Contratada se encontra |
<br>

### _Resposta_

A Classe Resposta guarda a informação de decisão da Empresa Candidata sobre a proposta feita pela Empresa Contratante.

| Atributos | Descrição |
| -------- | ------- | 
| Aceite ou Recusa | Informação de decisão sobre a proposta feita pela Empresa Candidata |

<br>

### _Pagamento_

A Classe Pagamento contém as informações necessárias para a realização do pagamento pela Empres Contratante.

| Atributos | Descrição |
| -------- | ------- | 
| Valor | Valor do pagamento |
| Dados do Destinatário | Dados do responsável da Empresa Contratante para realização do pagamento |
| Data do Pagamento | Dados sobre Data do Pagamento |

Possui as funções registra_pagamento(dados, valor), cria_nota_fiscal(dados, valor, data) e get_pagamento().

<br>

### _Banco Credenciado_

A Classe Banco Credenciado é responsável por realizar o processamento do pagamento.

| Atributos | Descrição |
| -------- | ------- | 
| Processamento do Pagamento | Processamento do pagamento realizado pela Empresa Contratante para a Empresa Contratada |

Possui a função processamento_bando().

<br>


### _Nota Fiscal_

A Classe Nota Fiscal contém as informações do pagamento realizado.

| Atributos | Descrição |
| -------- | ------- | 
| Informações do Pagamento | Contém as informações do pagamento, como valor, dados do beneficiado, pagador |

Possui a função nota_fiscal(dados, valor, data).
<br>