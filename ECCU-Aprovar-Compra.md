# ECCU por Leonardo Henrique de Oliveira Matos

* Leonardo Henrique de Oliveira Matos; TIA: 32139561

## CU Aprovar Compra

Identificador | CU004.
-- | --
Nome | Aprovação do Pagamento
Atores Envolvidos | Participante; RMO.
Descrição do CU | Solicitação de compra de Rifa.
Regras de Negócio | _Não Possui_
Pré-condições | Solicitação de Compra;
Pós-condições | Liberar o número da Rifa; Repassar para o participante.

## Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
  | 1- O sistema recebe o pedido de compra de ticket.
  | 2- O sistema avalia o pedido de compra.
  | 3- O sistema aprova o pedido de compra.
  | 4- O sistema aprova a realização do pagamento.
  | 5- O sistema registra os dados da compra.
  | 6- O sistema notifica o participante que a compra foi realizada com sucesso. 

## Fluxo Alternativo 1 - Passo 3 do Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
  | O sistema não aprova a compra ou pagamento não foi reconhecido.
  | O sistema notifica o participante que o pedido de compra foi cancelado.
O ator recebe a notificação que o pedido de compra foi recusado e CU encerrado. |  



