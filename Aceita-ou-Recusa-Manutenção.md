Especificação de Aceite ou Recusa de Solicitação de Manutenção

<img src="https://github.com/patrickperson/EloFix/blob/main/Pagamento_Pn_v3.PNG" width="1000">

<br>
<br>

***

### Casos de Realização do Pagamento - Visão do cliente


|   | Realizar Pagamento |
| -------- | ------- | 
| Identificador | CM003 |
| Atores | Principal: Empresa Contratante <br> Secundário: Empresa Contratada |
| Sumário  | Permite que a Empresa Contratante realize o pagamento para a Empresa Contratada |
| Complexidade  | Baixa |
| Pré-Condições | A Empresa Contratante deve ter selecionado uma das empresas candidatas para realização do serviço |
| Pós-Condições | Emissão da Nota Fiscal e notificação para a Empresa Contratada |
| Ponto de Inclusão | Não há |
| Ponto de Exclusão | Não há |


***

### Fluxo Principal


| Ações do Ator | Ações do Sistema |
| -------- | ------- | 
| 1. Empresa Contratante realiza a seleção da Empresa Candidata; | 2. Exibe opção de pagamento de 50% do serviço em boleto, gerado através do banco credenciado; |
| 3. Empresa Contratante realiza pagamento de 50%; <br> 4. Banco Credenciado processa o pagamento; | 5. Envio de notificação à Empresa Contratada sobre realização do pagamento; <br> 6. Disponibilização da 1° Nota Fiscal; |
| 7. Empresa Contratada inicia o Serviço; <br> 8. Empresa Contratada termina o Serviço; | 9. Exibe notificação de pagamento dos 50% restantes do serviço em boleto, gerado através do banco credenciado; |
| 10. Empresa Contratante realiza pagamento dos 50% restantes; <br> 11. Banco Credenciado processa o pagamento; | 12. Envio de notificação à Empresa Contratada sobre realização do pagamento; <br> 13. Disponibilização da 2° Nota Fiscal. |