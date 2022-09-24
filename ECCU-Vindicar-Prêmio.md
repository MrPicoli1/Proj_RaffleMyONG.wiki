# ECCU por Caio Sampaio.

*  Caio Sampaio Oliveira, TIA: 32195621.

## Regras de Negócio

Número   | Descrição
--------- | ------
RN6 | Limite de prazo para a vindicação do Prêmio.

## CU Vindicar Prêmio

Item | Descrição
-- | --
Identificador | CU006.
Nome | Vindicar prêmio.
Atores Envolvidos | Participante.
Descrição do CU | O participante vencedor vindica o prêmio.
Regras de Negócio | RN6.
Pré-condições | Rifa existente; Sorteio Realizado; Ter o número sorteado; Receber notificação sobre ter sido sorteado.
Pós-condições | Informação do status de vindicação do prêmio armazenado;  Escolha do método de entrega registrado.

### Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1 - O Ator vindica o prêmio clicando no botão de “Vindicar”. |  
  | 2 - O Sistema registra a escolha do Ator.
  | 3 - O Sistema libera o campo de escolha de método de entrega.
4 - O Ator seleciona a opção do método de entrega. |  
  | 5 - O Sistema registra a opção selecionada pelo Ator.
  | 6 - O Sistema notifica a ONG sobre o método de entrega escolhido pelo Ator e o CSU é encerrado.

### Fluxo Alternativo 1 - Passo 1 do Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1 - O Ator não vindica o prêmio clicando no botão de “Não Vindicar”. |  
  | 2 - O Sistema registra a escolha do Ator e o CSU é encerrado.