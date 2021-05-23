Beatriz Barsocchi Testa
<br>
RA: 11.117.015-5

## Especificação do Processo de Pagamento


<img src="https://github.com/patrickperson/EloFix/blob/main/Pagamento_Pn_v4.PNG" width="1000">

<br>
<br>

***

### Casos de Realização do Pagamento - Visão do cliente


|   | Realizar Pagamento |
| -------- | ------- | 
| Identificador | CM003 |
| Atores | Principal: Empresa Contratante <br> Secundário: Empresa Contratada, Banco Credenciado |
| Sumário  | Permite que a Empresa Contratante realize o pagamento para a Empresa Contratada |
| Complexidade  | Baixa |
| Pré-Condições | A Empresa Contratante deve estar logada no sistema Elofix <br> Empresa Contratante deve possuir pendência de pagamento |
| Pós-Condições | Emissão da Nota Fiscal e notificação para a Empresa Contratada |
| Ponto de Inclusão | Não há |
| Ponto de Exclusão | Não há |


***

### Explicação Básica do Fluxo
O pagamento é realizado pela Empresa Contratante em duas situações: 50% antes da realização do serviço, e 50% após a aprovação do serviço realizado.

<br>

### Fluxo Principal - Primeiro Pagamento

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Acessa a lista de solicitações em andamento, dentro da sessão "Acompanhe sua Solicitação"; | 2. Fornece lista de solicitações em andamento; |
| 3. Escolhe o serviço de manutenção desejado; | 4. Retorna informações do serviço com pagamento pendente; |
| 5. Seleciona pendência de pagamento; | 6. Exibe tela de pagamento do serviço em boleto (50%), gerado através do banco credenciado; |
| 7. Preenche os dados solicitados; <br> 8. Aceita os termos de serviço, completando a realização do pagamento de 50%; <br> | 9. Envia solicitação de pagamento para banco credenciado; <br> 10. Envio de notificação à Empresa Contratada sobre realização do pagamento; <br> 11. Disponibilização Nota Fiscal; <br> 12. Registro do Serviço como realizado.|

<br>

### Fluxo Principal - Segundo Pagamento

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Acessa a lista de solicitações em andamento, dentro da sessão "Acompanhe sua Solicitação"; | 2. Fornece lista de solicitações em andamento; |
| 3. Escolhe o serviço de manutenção desejado; | 4. Retorna informações do serviço com pagamento pendente; |
| 5. Avalia o serviço realizado como concluído; <br> 6. Seleciona pendência de pagamento; | 7. Exibe tela de pagamento do serviço em boleto (50%), gerado através do banco credenciado; |
| 8. Preenche os dados solicitados; <br> 9. Aceita os termos de serviço, completando a realização do pagamento de 50%; <br> | 10. Envia solicitação de pagamento para banco credenciado; <br> 11. Envio de notificação à Empresa Contratada sobre realização do pagamento; <br> 12. Disponibilização Nota Fiscal; <br> 13. Registro do Serviço como realizado.|

<br>

### Fluxo Alternativo - Serviço Avaliado como "Recusado"

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Acessa a lista de solicitações em andamento, dentro da sessão "Acompanhe sua Solicitação"; | 2. Fornece lista de solicitações em andamento; |
| 3. Escolhe o serviço de manutenção desejado; | 4. Retorna informações do serviço com pagamento pendente; |
| 6. Avalia o serviço realizado como recusado; <br> 7. Aguarda nova realização do serviço; | 8. Atualiza status do serviço como pendente. |