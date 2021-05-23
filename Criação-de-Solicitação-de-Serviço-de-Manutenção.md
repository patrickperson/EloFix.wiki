Jonathan Fellipe Francisco Batista
<br>
RA: 11.117.876-0

## Especificação de Criação de Solicitação de Serviço de Manutenção

<img src="https://github.com/patrickperson/EloFix/blob/main/Solicitação_Metade.v3.PNG" width="1000">

<br>
<br>

***

### Criação de Solicitação  de Serviço de Manutenção - Visão da Empresa Contratante


|   | Criação de Solicitação  de Serviço de Manutenção |
| -------- | ------- | 
| Identificador | CM001 |
| Atores | Principal: Empresa Contratante  <br> Secundário: Não há |
| Sumário  | Método utilizado pela Empresa Contratante para submeter uma nova solicitação de manutenção |
| Complexidade  | Baixa |
| Pré-Condições | Empresa contratante cadastrada no aplicativo <br> Informações cadastrais da solicitação coerentes |
| Pós-Condições | Notificação das empresas candidatas disponíveis <br> Visualização das Empresas Candidatas a realizar o serviço|
| Ponto de Inclusão | Não há |
| Ponto de Exclusão | Não há |

***
### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Empresa Contratante seleciona a opção de realizar uma nova solicitação; <br> 2. Empresa Contratante preenche os dados para solicitação de manutenção; | 3. O sistema verifica e exibe a consistência dos dados preenchidos; |
| 4. Empresa Contratante confirma a ação de envio da solicitação de manutenção; |5. O sistema informa a confirmação do envio de manutenção; <br> 6. O sistema realiza filtro de preferências e envia notificação de aceite para candidatas em potencial.|

### Fluxo Alternativo - Visão da Empresa Contratante: Passo 3 - Verifica a consistência dos dados preenchidos

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 5. Empresa Contratante refaz o preenchimento, corrigindo os campos apresentados; | 6. O sistema notifica à Empresa Contratante sobre inconsistências nos dados preenchidos, solicitando correção; |
| 7. Empresa Contratante confirma a ação de envio da solicitação de manutenção; | 8. O sistema informa a confirmação do envio de manutenção; <br> 9. Realiza filtro de preferências para empresa candidatas e envia notificação de aceite para candidatas em potencial; |
