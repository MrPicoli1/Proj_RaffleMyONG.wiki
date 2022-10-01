# ECCU por Caio Sampaio.

*  Caio Sampaio Oliveira, TIA: 32195621.

## CU Registrar a Efetuação da Entrega

Item | Descrição
-- | --
Identificador | CU07.
Nome | Registrar a efetuação da entrega.
Atores Envolvidos | ONG.
Descrição do CU | O participante vencedor confirma o recebimento do prêmio.
Regras de Negócio | _Não Possui._
Pré-condições | Rifa existente; Sorteio Realizado; Receber a notificação sobre o Método de Entrega escolhido pelo Participante vencedor ou a notificação sobre a confirmação de não entrega do prêmio do Participante vencedor; Envio do prêmio.
Pós-condições | Informação sobre o status da Entrega do Prêmio armazenado; Notificação sobre a entrega do prêmio enviado ao Participante vencedor.

### Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1 - O Ator entra na área de Registrar a Efetuação de Entregas. |  
  | 2 - O Sistema exibe todas as entregas de prêmios pendentes de registro de efetuação ou marcados como “Não Entregue”. Listando o Prêmio, o nome da Rifa sorteada, a data do sorteio e o status da entrega (Pendente de Registro de Efetuação ou Não Entregue).
3 - O Ator seleciona uma entrega de prêmio a ser registrada a efetuação. |  
  | 4 - O Sistema exibe o nome da Rifa, o número do ticket sorteado e as informações do Participante sorteado; e libera o campo de “Registrar a Efetuação da Entrega” para inserção da data de entrega.
5 - O Ator registra a efetuação da entrega do prêmio ao Participante vencedor inserindo a data da entrega. |  
  | 6 - O Sistema registra a data da efetuação da entrega do prêmio.
  | 7 - O Sistema notifica o Participante vencedor sobre a efetuação da entrega do prêmio e o CSU é encerrado.