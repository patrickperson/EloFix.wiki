Patrick de Sousa Pessoa
<br>
RA: 11.117.406-6


## Especificação de Aceite ou Recusa de Solicitação de Manutenção

<img src="https://github.com/patrickperson/EloFix/blob/main/Solicitação_Metade_2.2.PNG" width="1000">

<br>
<br>

***

### Aceite ou Recusa de Solicitação - Visão do cliente


|   | Aceite ou Recusa de Solicitação |
| -------- | ------- | 
| Identificador | CM002 |
| Atores | Principal: Empresa Contratante <br> Secundário: Empresas Candidatas |
| Sumário  | Método utilizado pela Empresa Contratante para selecionar a Empresa Contratada |
| Complexidade  | Média |
| Pré-Condições | Empresa Contratante solicitou serviço de manutenção; <br> Existência de Empresas Candidatas habilitadas a realizar o serviço. |
| Pós-Condições | Definição da Empresa Candidata selecionada; <br> Empresa Contratada é notificada; <br> Prosseguir para processo de pagamento para Empresa Contratada. |
| Ponto de Inclusão | Não há |
| Ponto de Exclusão | Não há |


***

### Fluxo Principal


| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Empresas Candidatas aceitaram o pedido de manutenção; | 2. Empresa Contratante é notificada sobre as Empresas Candidatas que aceitaram o pedido; |
| 3. Empresa Contratante seleciona Empresa Candidata dentre as opções disponíveis no sistema; | 4. Envio de confirmação do pedido de aquisição de serviço para a Empresa Candidata selecionada (agora, Empresa Contratada); <br> 5. Envio de notificação de recuso de serviço para as Empresas Candidatas não selecionadas; |