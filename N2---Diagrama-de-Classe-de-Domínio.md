# Projeto RaffleMyONG - 04N - 2022

## Diagrama de Classe de Domínio - Solicitação de registro

## Dicionário de Dados

Classe   | Descrição
--------- | ------
ONG | Entidade PJ e que não visa lucro. Possui Nome, CNPJ, Telefone, Endereço, E-mail e Documentos como atributos.
Participante | Entidade PF que tem interesse em adquirir tickets de rifas no sistema. Possui Nome, CPF, Endereço, Data de nascimento e Sexo como atributos.
Rifa | Sorteio de uma campanha de arrecadação que oferece um brinde para ser sorteado. Possui Nome da Rifa, Data de Sorteio, Data de Criação, Total de Tickets e Estado Junto a Loteria Federal (registrado ou não) como atributos.
Ticket | Bilhete numerado que compõe a Rifa e pode ser sorteado. Possui Número do Ticket como atributo.
Prêmio | O brinde a ser sorteado. Possui Descrição do prêmio como atributo.
Sorteio | Realização do sorteio do número do ticket. Possui Número do Ticket Sorteado, Estado (sorteado ou cancelado) e Método de Entrega como atributos.
Pedido | Pedido de compra de _n_ tickets de uma Rifa realizado por um Participante. Possui Preço como atributo.

## Diagrama de Classe de Domínio

![Diagrama de Classe de Domínio](https://user-images.githubusercontent.com/39320152/202921076-a432cd31-0cc9-4400-b687-e7ebd1b0cc9a.png)

