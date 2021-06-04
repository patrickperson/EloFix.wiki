Analisado e corrigido por todos os integrantes. 
<br>
Responsável da atividade:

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
| 1. Seleciona a opção de realizar uma nova solicitação; | 2. Exibe formulário de Solicitação de Serviço de Manutenção |
| 3. Preenche os dados para solicitação de serviço de manutenção; | 4. Verifica e exibe a consistência dos dados preenchidos; |
| 5. Confirma a ação de envio da solicitação de serviço de manutenção; |6. Informa a confirmação do envio de serviço de manutenção; <br> 7. Realiza filtro de preferências e envia notificação de aceite para candidatas em potencial.|

### Fluxo Alternativo - Verifica inconsistência no preenchimento da Proposta de Serviço de Manutenção

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Seleciona a opção de realizar uma nova solicitação; | 2. Exibe formulário de Solicitação de Serviço de Manutenção |
| 3. Preenche os dados para solicitação de serviço de manutenção; | 4. Verifica e exibe a inconsistência dos dados preenchidos, solicitando correção; |
| 5. Refaz o preenchimento, corrigindo os campos apontados como incorretos; | 6.  Verifica e exibe a inconsistência dos dados preenchidos, solicitando correção; | 7. Confirma a ação de envio da solicitação de serviço de manutenção; | 8. Informa a confirmação do envio de serviço de manutenção; <br> 9. Realiza filtro de preferências para empresa candidatas e envia notificação de aceite para candidatas em potencial; |
