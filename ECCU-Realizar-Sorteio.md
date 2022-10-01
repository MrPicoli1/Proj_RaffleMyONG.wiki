# ECCU por Caio Sampaio.

*  Caio Sampaio Oliveira, TIA: 32195621.

## CU Realizar Sorteio

Item | Descrição
-- | --
Identificador | CU005.
Nome | Realizar sorteio.
Atores Envolvidos | RMO (Equipe da RaffleMyONG).
Descrição do CU | O sistema realiza o sorteio, selecionando um número de ticket da Rifa.
Regras de Negócio | _Não Possui._
Pré-condições | Rifa existente.
Pós-condições | Informação do resultado do sorteio armazenado; Notificação sobre o resultado do sorteio enviado à ONG e ao Participante vencedor.

### Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1 - O Ator entra na área de sorteio de Rifas. |  
   | 2 - O Sistema exibe todas as Rifas com datas de sorteio para o dia corrente. Listando o nome da ONG dona da Rifa, o nome da Rifa e data de criação da Rifa.
3 - O Ator seleciona uma Rifa a ser sorteada. |  
   | 4 - O Sistema exibe todas as informações da Rifa selecionada e libera a opção de sortear um número de ticket.
5 - O Ator realiza o sorteio da rifa, clicando no botão “sortear um número de ticket”. |  
   | 6 - O Sistema seleciona um número de um ticket da Rifa a ser sorteada e exibe-o ao Ator.
7 - O Ator ratifica o resultado do sorteio clicando no botão “Registrar Resultado do Sorteio”. |  
   | 8 - O Sistema registra o resultado do sorteio.
   | 9 - O Sistema notifica o participante dono do ticket vencedor da rifa sobre o resultado do sorteio.
   | 10 - O Sistema notifica a ONG dona da rifa sobre o resultado do sorteio (com o número do ticket e Participante vencedor) e o CSU é encerrado.