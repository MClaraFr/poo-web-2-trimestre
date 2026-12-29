# Poo Web: API Laravel

API REST desenvolvida na disciplina de Programação Orientada a Objetos para Web (UniGuairacá), a partir do projeto-base da disciplina.

## O que foi implementado

- CRUD de categorias, clientes e produtos, com Form Requests e proteção contra mass assignment
- Autenticação com Laravel Sanctum (login e rotas protegidas por token)
- Documentação interativa da API com Scramble (`/docs/api`)
- Arquivos `.rest` em `resources/rest` para testar as rotas
- Ambiente em Docker

## Tecnologias

`Laravel` `PHP` `Sanctum` `Scramble` `MySQL` `Docker`

## Como rodar

1. Copie o arquivo de ambiente: `cp .env.example .env`
2. Suba os containers: `docker compose up -d`
3. Dentro do container da aplicação, instale as dependências, gere a chave e rode as migrations com seed:
   ```bash
   docker exec -it poo_web_php composer install
   docker exec -it poo_web_php php artisan key:generate
   docker exec -it poo_web_php php artisan migrate --seed
   ```
4. A API fica em `http://localhost:8182/api` e a documentação em `/docs/api`

## Observação

Projeto acadêmico. O front-end está em outro repositório: `poo-web-2-trimestre-front`.
