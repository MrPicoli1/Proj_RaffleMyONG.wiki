# Projeto RaffleMyONG - 04N - 2022

## Dicionário de Dados

Ator   | Descrição
--------- | ------
ONG | Entidade PJ e que não visa lucro.
Participante | Entidade PF que tem interesse em adquirir tickets de rifas no sistema.
RMO | Equipe da empresa dona do sistema (RaffleMyONG).

Casos de Uso   | Descrição
--------- | ------
Solicitar Registro | Área onde a ONG solicitara o registro no sistema.
Aprovar Registro | Área onde a RMO libera acessos ao sistema RMO.
Solicitar Criação da Rifa | Área do sistema onde a ONG solicita a criação de uma rifa.
Criar a Rifa | O sistema RMO cria a rifa solicitada pela ONG.
Solicitar a compra da Rifa |  O participante solicita a compra de um ticket da rifa.
Aprovar compra | O sistema valida a compra, verificando se os dados são válidos.
Liberar número da Rifa e repassar para participante | O sistema disponibiliza o número do ticket da rifa ao participante após validação.
Realizar sorteio | O sistema realiza o sorteio.
Vindicar prêmio | O participante vencedor vindica o prêmio.
Confirmar o recebimento do prêmio | O participante vencedor confirma o recebimento do prêmio.
Registrar a efetuação da entrega | A ONG registra que o prêmio foi entregue ao participante vencedor.

## Diagramas de Caso de Uso - Solicitação de registro

### Lista de Processos para cada Ator

* ONG: Solicitar registro;
* RMO: Aprovar registro.

![Caso_1](https://user-images.githubusercontent.com/83010918/190929277-8975c8ad-085a-4c93-addb-e03ef8c2eb41.png)


## Diagramas de Caso de Uso - Criação de Rifa

### Lista de Processos para cada Ator

* ONG: Solicitar Criação da Rifa;
* RMO: Criar a Rifa;
* Loteria Federal: Aprovar criação da Rifa.

![Caso_2](https://user-images.githubusercontent.com/83010918/190929282-fed154db-56ca-4492-af07-01d2bb81d2fe.png)


## Diagramas de Caso de Uso - Compra da Rifa

### Lista de Processos para cada Ator

* Participante: Solicitar a compra de Rifa;
* RMO: Aprovar compra; Liberar número da Rifa e repassar para participante.

![Diagrama caso de uso](https://user-images.githubusercontent.com/84693356/190876731-a954ac16-76d9-4318-ab10-7f17c9b13bf0.png)

## Diagramas de Caso de Uso - Sorteio e Entrega de Prêmio

### Lista de Processos para cada Ator

* Equipe RMO: Realizar sorteio;
* Participante: Vindicar prêmio; Confirmar o recebimento do prêmio;
* ONG: Registrar a efetuação da entrega.

![Caso 4](https://user-images.githubusercontent.com/39320152/190870882-47870b13-ad61-4440-a5ea-94eddda50a65.png)
![Caso 4](https://user-images.githubusercontent.com/39320152/193412084-40ecbece-d2c5-4882-9d4b-14d7f6987a34.png)