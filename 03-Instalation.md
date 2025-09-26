# 1. Instalação

Segue as instruções de como rodar o frontend e backend.

## 1.1 Frontend

WIP

## 1.2 Backend

Para rodar o projeto siga o exemplo do `.env.example` na pasta `/backend`, para ter as variáveis de ambiente. É necessário ter instalado na sua máquina o [docker](https://docs.docker.com/engine/install/) e o [Maven](https://maven.apache.org/install.html).

Por fim, rode o comando abaixo na pasta `/backend`:

#### Para construir os containers necessários:
```bash
docker compose up --build
```

#### Para destruir todos os containers:
```bash
docker compose down -v
```