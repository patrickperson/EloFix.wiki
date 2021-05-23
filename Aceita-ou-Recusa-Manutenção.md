Patrick de Sousa Pessoa
<br>
RA: 11.117.406-6


## Especificação de Aceite ou Recusa de Solicitação de Serviço de Manutenção

<img src="https://github.com/patrickperson/EloFix/blob/main/Solicitação_Metade_5.PNG" width="1000">

<br>
<br>

***

### Aceite ou Recusa de Solicitação de Serviço de Manutenção - Visão do cliente


|   | Aceite ou Recusa de Solicitação |
| -------- | ------- | 
| Identificador | CM002 |
| Atores | Principal: Empresa Candidata <br> Secundário: Empresa Contratante |
| Sumário  | Método utilizado pela Empresa Contratante para selecionar a Empresa Contratada |
| Complexidade  | Média |
| Pré-Condições | Empresa deve estar logada no sistema Elofix |
| Pós-Condições | Decisão da Empresa Candidata; <br> Empresa Contratante é notificada; <br> Prosseguir para processo de seleção da Empresa Candidata. |
| Ponto de Inclusão | Não há |
| Ponto de Exclusão | Não há |


***
### Explicação Básica do Fluxo
Empresa Candidata registra no sistema de aceita ou recusa a Solicitação de Manutenção apresentada pelo sistema.

<br>

### Fluxo Principal - Aceite da Solicitação de Manutenção

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Acessa lista de solicitações em andamento, na aba "Atualizar pedidos em andamento"; | 2. Sistema fornece lista de solicitações; |
| 3. Escolhe o serviço de manutenção desejado para tomada da decisão; | 4. Retorna informações do pedido selecionado; |
| 5. Aceita o pedido de manutenção; | 6. Registra o aceite da solicitação de serviço de manutenção; <br> 7. Notifica Empresa Contratante sobre o aceite. |

<br>

### Fluxo Alternativo - Recusa da Solicitação de Manutenção

| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Acessa lista de solicitações em andamento, na aba "Atualizar pedidos em andamento"; | 2. Sistema fornece lista de solicitações; |
| 3. Escolhe o serviço de manutenção desejado para tomada da decisão; | 4. Retorna informações do pedido selecionado; |
| 5. Recusa o pedido de manutenção; | 6. Registra a recusa da solicitação de serviço de manutenção; <br> 7. Notifica Empresa Contratante sobre a recusa. |