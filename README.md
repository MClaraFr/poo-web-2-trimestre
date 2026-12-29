<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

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
3. Instale as dependências, gere a chave e rode as migrations com seed dentro do container
4. A API fica em `http://localhost:8182/api` e a documentação em `/docs/api`

## Observação

Projeto acadêmico. O front-end está em outro repositório: `poo-web-2-trimestre-front`.
