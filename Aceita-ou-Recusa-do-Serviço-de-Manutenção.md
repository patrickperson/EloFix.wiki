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
| Pré-Condições | Empresa logada no sistema Elofix |
| Pós-Condições | Definição da Empresa Candidata selecionada; <br> Empresa Contratada é notificada; <br> Prosseguir para processo de pagamento para Empresa Contratada. |
| Ponto de Inclusão | Não há |
| Ponto de Exclusão | Não há |


***

### Fluxo Principal


| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Empresa Candidata acessa lista de solicitações em andamento; | 2. Sistema fornece lista de solicitações; |
| 3. Empresa Candidata acessa pedido de manutenção específico; | 4. Sistema fornece informações do pedido específico; |
| 5. Empresa Candidata aceita/recusa o pedido de manutenção; | 6. Empresa Contratante é notificada sobre as Empresas Candidatas que aceitaram o pedido; |