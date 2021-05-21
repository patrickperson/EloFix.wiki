<img src="https://github.com/patrickperson/EloFix/blob/main/Diagrama%20de%20Classes_v4.PNG" width="1000">


***


## Dicionário do Diagrama de Classes

### _Empresa_

A Classe Empresa é a classe-mãe abstrata dos atores do sistema (Empresa Contratada e Empresa Contratante)

| Atributos | Descrição |
| -------- | ------- | 
| CNPJ | Cadastro Nacional da Pessoa Jurídica - Número de Identificação da Empresa |
| Razão Social | Nome jurídico, o qual vai nos contratos e documentos oficiais do negócio |
| Ramo de Atuação | Segmento do mercado no qual a empresa está inserida |
<br>

### _Empresa Contratada_

Classe-filha de Empresa, portanto herda seus atributos.

<br>

### _Empresa Contratante_

Classe-filha de Empresa, portanto herda seus atributos.

<br>

### _Filiais_

Agregação da Classe Empresa, possuindo adicionalmente o Endereço como objeto adicional.

| Atributos | Descrição |
| -------- | ------- | 
| Endereço | Local onde a Empresa possui sua filial |
<br>

### _Atividade Manutenção_

A Classe Atividade Manutenção guarda a informação de Status do serviço de manutenção.

| Atributos | Descrição |
| -------- | ------- | 
| Status | Mostra em qual etapa do processo de manutenção a Empresa Contratada se encontra |
<br>

### _Proposta_

A Classe Proposta guarda a informação de decisão da Empresa Contratante sobre a proposta feita pela Empresa Candidata (após contratada, se torna Empresa Contratada).

| Atributos | Descrição |
| -------- | ------- | 
| Aceite ou Recusa de Manutenção | Informação de decisão sobre a proposta feita pela Empresa Candidata |
| Descrição do problema | Descrição detalhada do problema a ser resolvido |
| Valores propostos | Valores propostos pela Empresa Candidata sobre o serviço | 
| Dados das Empresas Candidatas | Dados cadastrais das Empresas Candidatas em questão |
<br>

### _Solicitação de Manutenção_

Após o aceite da proposta, essa Classe guarda as informações da Solicitação de Manutenção.

| Atributos | Descrição |
| -------- | ------- | 
| Localidade da Empresa | Local onde a empresa se encontra |
| Data limite de execução do pedido | Data máxima para que a Empresa Contratada realize o serviço |
| Descrição da atividade | Informação de qual será a atividade de manutenção a ser realizada |
| ID | Número de Identificação da Solicitação |
| Empresa Contratada | Nome e dados da Empresa Contratada |
| Lista de Empresas Candidatas | Histórico de Dados das Empresas Candidatas que participaram da seleção |
<br>

### _Preferências_

Composição da Classe Empresa, possuindo informações de Faixa de preço e Data limite de execução.

| Atributos | Descrição |
| -------- | ------- | 
| Faixa de Preço | Valores limite de mínimo e máximo do preço desejado |
| Data limite de execução | Data máxima desejada para o fim do serviço de manutenção |
<br>

### _Pagamento_

A Classe Pagamento contém as informações necessárias para a realização do pagamento pela Empres Contratante.

| Atributos | Descrição |
| -------- | ------- | 
| Valor | Valor do pagamento |
| Dados do Destinatário | Dados do responsável da Empresa Contratante para realização do pagamento |
<br>

### _Banco Credenciado_

A Classe Banco Credenciado é responsável por realizar o processamento do pagamento.

| Atributos | Descrição |
| -------- | ------- | 
| Processamento do Pagamento | Processamento do pagamento realizado pela Empresa Contratante para a Empresa Contratada |
<br>


### _Nota Fiscal_

A Classe Nota Fiscal contém as informações do pagamento realizado.

| Atributos | Descrição |
| -------- | ------- | 
| Informações do Pagamento | Contém as informações do pagamento, como valor, dados do beneficiado, pagador |
<br>