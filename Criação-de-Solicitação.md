Especificação de Criação de Solicitação

<img src="https://github.com/patrickperson/EloFix/blob/main/Solicitação_Metade.PNG" width="1000">

<br>
<br>

***

### Criação de Solicitação - Visão da Empresa Contratante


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
| 1. Empresa Contratante preenche os dados cadastrais para solicitação de manutenção; | 3. Verifica a consistência dos dados preenchidos; |
| 2. Empresa Contratante confirma os preenchidos, formalizando o envio; | 4. Exibe tela de confirmação da solicitação de manutenção; <br> 5. Realiza filtro de preferências para empresa contratadas e envia notificação de aceite para as candidatas em potencial; |

### Fluxo Alternativo - Visão da Empresa Contratante: Passo 3 - Verifica a consistência dos dados preenchidos

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 4. Empresa Contratante refaz o preenchimento corrigindo os campos apresentados; | 3. Notifica a Empresa Contratante inconsistência nos dados preenchidos, solicitando manutenção; |

### Fluxo Alternativo - Visão da Empresa Contratante: Passo 2 - Empresa Contratante confirma os dados solicitados, formalizando o envio

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 3. Empresa Contratante verifica erro e refaz o preenchimento corrigindo os campos com erros; | 4. Atualiza tela de confirmação de envio com os campos que foram modificados; |