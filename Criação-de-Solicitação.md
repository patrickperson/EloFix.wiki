Especificação de Criação de Solicitação

<img src="https://github.com/patrickperson/EloFix/blob/main/Solicitação_Metade.PNG" width="1000">

<br>
<br>

***

### Criação de Solicitação - Visão do cliente


|   | Criação de Solicitação |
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
| 1. Empresa Contratante preenche os dados cadastrais para solicitação de manutenção; | 2. Verifica a consistência dos dados preenchidos; |
| 3. Empresa Contratante confirma os dados solicitados e aceita os termos de uso do aplicativo; | 4. Exibe confirmação da solicitação de manutenção; <br> 5. Realiza filtro de preferências para empresa contratadas e envia notificação de aceite para as candidatas em potencial; |