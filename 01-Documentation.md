# 1. Diagramas do projeto

Foi elaborado, utilizando a ferramenta UML, diagramas de Classe e de Casos de Uso para detalhar o funcionamento do negócio e as funcionalidades existentes. Segue abaixo as imagens:

<p style="text-align: center"><a id="Imagem1">Imagem (1). Diagrama do modelo lógico do banco de dados</a></p>

![Diagrama de Classe](Diagramas/Diagrama%20modelo%20logico%20do%20banco%20de%20dados.png)

<p style="text-align: center"><a id="Imagem2">Imagem (2). Diagrama de Casos de Uso</a></p>

![Diagrama de Casos de Uso](Diagramas/Diagrama%20de%20Caso%20de%20Uso.png)

Conforme as imagens acima identificamos 4 (quatro) Entidades: `User`, `Review`, `Product`, `Tag`. Também identificamos algumas funcionalidades.

# 2. Entidades & Funcionalidades

Descreveremos aqui as entidades e as funcionalidades associadas.

## 2.1 User

Um `user` pode consistir de um usuário sem cadastro (visitante) ou com cadastro (`standard` e `admin`, ambos identificados pela classe *enumeration* na [Imagem 1](#Imagem1)). Sendo um usuário sem cadastro **nada** será persisitido no banco de dados **nem** este poderá executar a maior parte das funcionalidades, com exceção de **pesquisar** e **cadastrar uma conta**. Sendo um usuário com cadastro este terá persisitido no banco:

- `name`: nome do usuário;
- `email`: email do usuário;
- `password`: senha do usuário;
- `userType`: Tipo de usuário, padrão será o `standard`.

Além disto, ele poderá pesquisar, atualizar senha e nome de sua conta, registrar Tag's no software, manter uma review por produto, avaliar outras review's como sendo útil ou não útil e por fim, manter um produto.

### 2.1.1 Regras

Estas ações abaixo podem e devem passar por validação de um `user` `admin`:
- Um `user` cadastrado sugere uma `tag` (existente ou nova) a ser adicionada a um `product`.
- Um `user` pode criar um `product`, se o mesmo não existir. Do contrário ele pode atualizar um `product`.
- Um `user` pode fazer uma `review` por `product`, sendo obrigatório um `title`, `description`, `pros` e `cons`.

## 2.2 Review

Uma `review` consiste numa avaliação feita por um `user` sobre **um** `product`. Sendo assim, um user pode ter várias `review`'s contudo cada `review` pode ser de apenas um `product`. Será persistido no banco:

- `title`: Título da avaliação;
- `description`: avaliação mais detalhada do `product`;
- `pros`: Lista dos prós daquele `product`;
- `cons`: Lista dos contras daquele `product`;
- `rating`: Avaliação em formato de estrela;
- `likes`: Contador que indica quantos outros `user`'s acharam aquela `review` boa;
- `dislikes`: Contador que indica quantos outros `user`'s acharam aquela `review` ruim;
- `createdAt`: Data de criação desta `review`;
- `updatedAt`: Data de edição desta `review`.

### 2.2.1 Regras

- Uma `review` só existe no contexto de um `user` com um `product`. Sendo assim não existe `review`'s **sem** `user` e/ou **sem** `product`, conforme [Imagem 1](#Imagem1).

## 2.3 Product

Um `product` é o item principal do software do qual os `user`'s procuram saber suas `review`'s. Será persisitido no banco:

- `name`: Nome do `product`;
- `description`: Informações promocionais e técnicas do `product`;
- `tag`: Lista de `tag`'s que categorizam o `product` e ajudam na filtragem para os `user`'s;
- `overallRating`: Uma média do valore `rating` de cada `review`;
- `createdAt`: Data de criação;
- `updatedAt`: Data de atualização.

### 2.3.1 Regras

- Um `product` pode ser criado por um `user` cadastrado, caso não exista. Do contrário, o mesmo pode indicar uma atualização no `product`. Para impedir duplicidade;

## 2.4 Tag

Uma `tag` é um rótulo que categoriza um `product`, desta forma o mesmo pode ter várias `tag`'s. Será persisitido no banco:

- `name`: Nome da categoria (ex.: smartphone 5G);
- `description`: detalhes adicionais da categoria (ex.: inclui tecnologia 5G de comunicação)

### 2.4.1 Regras

- Uma `tag` pode ser criada por um `user` `standard`, um `user` `admin` irá avaliar se é uma categoria válida.

## 3. Documentação Frontend

- Para visualizar a documentação completa do Frontend, siga os passos abaixo:

Acesse a pasta /frontend do projeto.

Instale as dependências necessárias com:
- npm install

Em seguida, execute o comando para gerar a documentação:

npm run docs

Esta documentação inclui:

- Estrutura de pastas e organização dos módulos;

- Descrição dos principais componentes React e seus props;

- Exemplo de uso dos hooks personalizados;

- Fluxos de navegação e renderização condicional por rotas;

- Guia de estilização com Material UI (MUI);

- Exemplos de integração com a API através de Axios e interfaces genéricas.

Abaixo, seguem algumas imagens ilustrando a documentação e a interface das principais páginas do sistema:

<img width="1591" height="799" alt="image" src="https://github.com/user-attachments/assets/db7c28fb-6ff6-4d00-8ef1-e022ff71a894" />
<img width="1920" height="1000" alt="image" src="https://github.com/user-attachments/assets/4b038300-0292-47d6-b92e-e660252846cc" />
<img width="1920" height="1000" alt="image" src="https://github.com/user-attachments/assets/86d42d64-06a7-47b3-93ba-5e0b5281d387" />
<img width="1920" height="1000" alt="image" src="https://github.com/user-attachments/assets/ab6b2920-d8b5-4cfd-a4a4-3d64ecd4cf7b" />
<img width="1920" height="1000" alt="image" src="https://github.com/user-attachments/assets/94b37074-b19e-455e-85b9-d149f7dbb7d2" />

## 4. Documentação Backend

Para mais informações técnicas, siga [as intruções de instalação](https://github.com/marceloareas/TrustReview/wiki/03-Instalation) e depois na pasta `/backend` execute:

```bash
mvn javadoc:javadoc
```

Na pasta `/backend/target/site/apidocs` encontre o arquivo `index.html` para ver toda a documentação do backend.

Além disto, enquanto há a execução do projeto, pode-se verificar os endpoints com as documentações e formatos esperados para o uso correto da API via Swagger:
```
http://localhost:8080/swagger-ui/index.html#/
```

Abaixo, imagens referentes à estas documentações:
<img width="1551" height="827" alt="image" src="https://github.com/user-attachments/assets/217dafe0-b4b0-486f-9120-c459d2279e9e" />
<img width="1504" height="810" alt="image" src="https://github.com/user-attachments/assets/91e64f62-fb3f-4aab-9226-fa736b5c6033" />
<img width="1466" height="882" alt="image" src="https://github.com/user-attachments/assets/c8adb396-6695-4c88-8b30-7706e3223099" />

Exemplo da documentação do endpoint de avaliações, suas respostas e schema esperado:
<img width="1177" height="942" alt="image" src="https://github.com/user-attachments/assets/a85f3aad-1753-43b3-871e-fc945632aae6" />
<img width="1181" height="695" alt="image" src="https://github.com/user-attachments/assets/1228dd67-ad54-4d4e-b023-355e44787603" />

Ademais, algumas imagens da documentação referente ao código, após a execução do comando supracitado.

<img src="./Screenshots/overview.PNG" />

<img src="./Screenshots/productController.PNG" />
