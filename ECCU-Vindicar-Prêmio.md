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
1 - O Ator entra na área de vindicar prêmios |   
   | 2 - O Sistema exibe todos os prêmios pendentes de vindicação, dentro da data limite. Listando o número do ticket, o nome da Rifa, o nome da ONG dona da Rifa, o Prêmio, a data do sorteio e a data limite de vindicação.
3 - O Ator seleciona um prêmio a ser vindicado. |   
   | 4 - O Sistema exibe uma caixa com as opções “Vindicar” ou “Não Vindicar” 
5 - O Ator vindica o prêmio clicando no botão de “Vindicar”. |   
   | 6 - O Sistema registra a escolha do Ator.
   | 7 - O Sistema libera o campo de escolha de método de entrega
8 - O Ator seleciona a opção do método de entrega e preenche o formulário de informações para a entrega (nome, sexo, data nascimento, endereço residencial, CPF). |   
   | 9 - O Sistema registra a opção selecionada pelo Ator.
   | 10 - O Sistema notifica a ONG sobre o método de entrega escolhido pelo Ator com o formulário de informações para a entrega e o CSU é encerrado.

### Fluxo Alternativo 1 - Passo 4 do Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1 - O Ator não vindica o prêmio clicando no botão de “Não Vindicar”. |  
  | 2 - O Sistema registra a escolha do Ator e o CSU é encerrado.