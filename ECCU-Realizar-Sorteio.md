# ECCU por Caio Sampaio.

*  Caio Sampaio Oliveira, TIA: 32195621.

## CU Realizar Sorteio

Item | Descrição
-- | --
Identificador | CU008.
Nome | Realizar sorteio.
Atores Envolvidos | RMO (Equipe da RaffleMyONG).
Descrição do CU | O sistema realiza o sorteio, selecionando um número de ticket da Rifa.
Regras de Negócio | _Não Possui._
Pré-condições | Rifa existente.
Pós-condições | Informação do resultado do sorteio armazenado; Notificação sobre o resultado do sorteio enviado à ONG e ao Participante vencedor.

### Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1 - O Ator realiza o sorteio da rifa, recebendo o número do ticket vencedor. |  
2 - O Ator registra o resultado do sorteio, informando o número do ticket vencedor. |  
  | 3 - O Sistema registra o resultado do sorteio.
  | 4 - O Sistema notifica o participante dono do ticket vencedor da rifa sobre o resultado do sorteio.
  | 5 - O Sistema notifica a ONG dona da rifa sobre o resultado do sorteio e o CSU é encerrado.

