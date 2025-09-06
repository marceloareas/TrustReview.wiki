# Diagramas do projeto

Foi elaborado, utilizando a ferramenta UML, diagramas de Classe e de Casos de Uso para detalhar o funcionamento do negócio e as funcionalidades existentes. Segue abaixo as imagens:

<a id="Imagem1"><p style="text-align: center">Imagem (1). Diagrama de Classe</p></a>

![Diagrama de Classe](Diagramas/Diagrama%20de%20Classe.png)

<a id="Imagem2"><p style="text-align: center">Imagem (2). Diagrama de Casos de Uso</p></a>

![Diagrama de Casos de Uso](Diagramas/Diagrama%20de%20Caso%20de%20Uso.png)

Conforme as imagens acima identificamos 4 (quatro) Entidades: `User`, `Review`, `Product`, `Tag`. Também identificamos algumas funcionalidades.

# Entidades & Funcionalidades

Descreveremos aqui as entidades e as funcionalidades associadas.

## User

Um usuário pode consistir de um usuário sem cadastro (visitante) ou com cadastro (`standart` e `admin`, ambos identificados pela classe *enumeration* na [Imagem 1](#Imagem1)). Sendo um usuário sem cadastro **nada** será persisitido no banco de dados **nem** este poderá executar a maior parte das funcionalidades, com exceção de **pesquisar** e **cadastrar uma conta**. Sendo um usuário com cadastro este terá persisitido no banco:

- `name`: nome do usuário;
- `email`: email do usuário;
- `password`: senha do usuário;
- `userType`: Tipo de usuário, padrão será o `standart`.

Além disto, ele poderá pesquisar, atualizar senha e nome de sua conta, registrar Tag's no software, manter uma review por produto, avaliar outras review's como sendo útil ou não útil e por fim, manter um produto.

### Regras

Estas ações abaixo podem e devem passar por validação de um `user` `admin`
- Um `user` cadastrado sugere uma `tag` (existente ou nova) a ser adicionada a um `product`.
- Um `user` pode criar um `product`, se o mesmo não existir. Do contrário ele pode atualizar um `product`.
- Um `user` pode fazer uma `review` por `product`, sendo obrigatório um `title`, `description`, `pros` e `cons`.

## Tag