# ECCU por Guilherme Picoli.

*  Guilherme Picoli Rodrigues, TIA: 32147317.

## CU Solicitar Registro

Número | Regras de Negócio
-- | --
RN1 | Contas de acesso serão criadas somente após verificação dos dados fornecidos.
RN2 | ONG deve apresentar certidões negativas de improbidade administrativa, inelegibilidade e tempo de operação maior do que 5 anos.

## Caso Solicitar Registro

Identificador | CU001.
-- | --
Nome | Solicitar Registro.
Atores Envolvidos | ONG.
Descrição do CU | Solicitação de Criação de Conta na plataforma RMO.
Regras de Negócio | RN1, RN2.
Pré-condições | Formulário de Afiliação de ONG exibido.
Pós-condições | Informação da ONG armazenada, Estado da Aprovação de Registrado.

## Fluxo Principal

Ações do Ator | Ações do Sistema
-- | --
1- ONG Entra em Solicitar Registro |  
  | 2-  Sistema apresenta formulário de Registro
3- ONG informa email, CNPJ, Nome da ONG, Telefone, endereço e documentos solicitados. |  
  | 4- Sistema busca por e-mail e CNPJ por cadastro anterior.
  | 5- Sistema armazena os dados para validação.
  | 6- Após 24 horas retorna um email avisando o registro.
7- ONG faz Login na plataforma. |  

