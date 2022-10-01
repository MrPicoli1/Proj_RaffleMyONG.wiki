# ECCU por Guilherme Picoli.

*  Guilherme Picoli Rodrigues, TIA: 32147317.

## Regras de Negócio Casos de Uso

Número | Regras de Negócio
-- | --
RN3 | Informações válidas para a criação da Rifa.
RN4 | Não ter sofrido Penalizações em Rifas criadas anteriormente.
RN5 | Não podem ser criadas mais de 2 Rifas simultaneamente.

## CU Solicitar Criação de Rifa

Identificador | CU002.
-- | --
Nome | Solicitar Criação de Rifa.
Atores Envolvidos | ONG.
Descrição do CU | Solicita a Criação de uma Rifa na Plataforma RMO.
Regras de Negócio | RN3, RN4, RN5.
Pré-condições | Formulário de Criação de Rifa.
Pós-condições | Dados da Rifa armazenados, Criação da Rifa e disponibilização da mesma para compra.

## Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1- Solicita a Criação da Rifa. |  
  | 2- Verifica se a ONG está elegível a Criação da Rifa.
  | 3- Disponibiliza Formulário para preenchimento.
4- Preenche o Formulário com Nome da Rifa, total de Tickets para a Rifa, tempo até o sorteio e Premio. |  
  | 5- Rifa Criada pelo Sistema.
  | 6- Notificação a ONG que Rifa foi criada
  | 7- Sistema Registra Rifa Junto a Loteria Federal.
  | 8- Notifica a ONG sobre Registro da Rifa junto a Loteria Federal
  | 9- Sistema Disponibiliza Rifa para Compra.
