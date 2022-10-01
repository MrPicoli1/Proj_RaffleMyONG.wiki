# ECCU por Caio Sampaio.

*  Caio Sampaio Oliveira, TIA: 32195621.

## Regras de Negócio

Número   | Descrição
--------- | ------
RN7 | Limite de prazo para a confirmação do recebimento do Prêmio.

## CU Confirmar Recebimento do Prêmio

Item | Descrição
-- | --
Identificador | CU008.
Nome | Confirmar recebimento do prêmio.
Atores Envolvidos | Participante.
Descrição do CU | A ONG registra que o prêmio foi entregue ao participante vencedor.
Regras de Negócio | RN7.
Pré-condições | Rifa existente; Sorteio Realizado; Prêmio vindicado; Envio do prêmio; Receber a notificação sobre a efetuação da entrega do prêmio.
Pós-condições | Informação sobre o status do recebimento do Prêmio armazenado.

### Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1 - O Ator entra na área de Confirmar o Recebimento de Prêmios. |  
  | 2 - O Sistema exibe todos os prêmios pendentes de confirmação, dentro da data limite. Listando o Prêmio, o número do ticket sorteado, o nome da Rifa, o nome da ONG dona da Rifa, a data da efetuação da entrega e a data limite de confirmação.
3 - O Ator seleciona um recebimento de prêmio a ser confirmado. |  
  | 4 - O Sistema exibe uma caixa com as opções “Recebido” ou “Não Recebido”.
5 - O Ator confirma o recebimento do prêmio clicando no botão de “Recebido”. |  
  | 6 - O Sistema registra a escolha do Ator e o CSU é encerrado.

### Fluxo Alternativo 1 - Passo 5 do Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1 - O Ator não confirma o recebimento do prêmio clicando no botão de “Não Recebido”. |  
  | 2 - O Sistema registra a escolha do Ator.
  | 3 - O Sistema notifica a ONG sobre o não recebimento do prêmio.
  | 4 - O Sistema notifica a ONG sobre a necessidade do envio do Prêmio e o CSU é encerrado.