# Projeto RaffleMyONG - 04N - 2022

## Dicionário de Dados

Ator   | Descrição
--------- | ------
ONG | Acoes realisadas pela entidade PJ e que nao visa lucro
Participante | Acoes realisadas por entidade PF que tem enteresse no sistema
RMO | Acoes realisadas pela empresa dona do sistema

Casos de Uso   | Descrição
--------- | ------
Solicitar Registro | Area onde a ONG solicitara o registro no sistema
Aprovar Registro | Area onde a RMO liberere acessos ao sistema RMO
Solicitar criação da Rifa | Area do sistema onde a ONG solicita a criacao de uma rifa
Criar a Rifa | O sistema RMO cria a rifa solicitada pela ONG
Solicitar a compra de Rifa |  O participante Solicita a compra de uma rifa
Validar a solicitação de compra | O sistema valida a compra, verificando se os dados sao validos
Disponibilizar número de Rifa | O sistema disponibiliza o numero da rifa ao participante apos validacao
Realizar sorteio | O sistema realiza o sorteio 
Vindicar prêmio | O participante vencedor vindica o premio
Confirmar o recebimento do prêmio | o participante vencedor confirma o recebimento do premio
Registrar a efetuação da entrega | A ONG registra que o premio foi entregue ao particopante vencedor

## Diagramas de Caso de Uso - Solicitação de registro

### Lista de Processos para cada Ator

* ONG: Solicitar Registro;
* RMO: Aprovar Registro.

![Caso 1](https://user-images.githubusercontent.com/83010918/190863116-19e59410-946c-4b83-9841-8e62b9421357.PNG)

## Diagramas de Caso de Uso - Criação de Rifa

### Lista de Processos para cada Ator

* ONG: Solicitar criação da Rifa;
* RMO: Criar a Rifa;
* Loteria Federal: Aprovar criação da Rifa.

![Caso 2](https://user-images.githubusercontent.com/83010918/190863131-bb408cef-afa9-4715-aa1b-65f53935db26.PNG)

## Diagramas de Caso de Uso - Compra da Rifa

### Lista de Processos para cada Ator

* Participante: Solicitar a compra de Rifa;
* RMO: Validar a solicitação de compra; Disponibilizar número de Rifa.

![Diagrama caso de uso](https://user-images.githubusercontent.com/84693356/190876731-a954ac16-76d9-4318-ab10-7f17c9b13bf0.png)

## Diagramas de Caso de Uso - Sorteio e Entrega de Prêmio

### Lista de Processos para cada Ator

* Equipe RMO: Realizar sorteio;
* Participante: Vindicar prêmio; Confirmar o recebimento do prêmio;
* ONG: Registrar a efetuação da entrega.

![Caso 4](https://user-images.githubusercontent.com/39320152/190870882-47870b13-ad61-4440-a5ea-94eddda50a65.png)