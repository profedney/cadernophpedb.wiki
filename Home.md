# Caderno PHP e banco de dados do prof Edney

# Tutoria 1: Olá Mundo PHP

Neste tutorial, vamos ensinar como criar sua primeira página PHP, passo a passo.

## Tópicos:

1. [Baixar e Instalar o XAMPP](#1-baixar-e-instalar-o-xampp)
2. [Rodar o Apache e o MySQL](#2-rodar-o-apache-e-o-mysql)
3. [Criar arquivo index.php no VSCode](#3-criar-arquivo-indexphp-no-vscode)
4. [Criar um arquivo básico HTML:5](#4-criar-um-arquivo-b%C3%A1sico-html5)
5. [Inserir a tag PHP](#5-inserir-a-tag-php)
6. [Inserir o comando ECHO](#6-inserir-o-comando-echo)

---

## 1. Baixar e Instalar o XAMPP

Para começar, é necessário baixar o XAMPP, que é um pacote de software livre que contém o servidor Apache, MySQL, PHP e Perl. Siga os passos abaixo:

- Acesse o site oficial do XAMPP: [https://www.apachefriends.org/pt_br/index.html](https://www.apachefriends.org/pt_br/index.html)
- Baixe o instalador compatível com o seu sistema operacional.
- Execute o instalador e siga as instruções na tela para concluir a instalação.

## 2. Rodar o Apache e o MySQL

Após a instalação do XAMPP, é necessário iniciar os serviços do Apache e MySQL. Siga os passos abaixo:

- Abra o painel de controle do XAMPP.
- Clique nos botões "Start" ou "Iniciar" ao lado do Apache e MySQL para iniciar os serviços.

## 3. Criar arquivo index.php no VSCode

Agora, vamos criar um arquivo PHP básico utilizando o editor de código VSCode. Siga os passos abaixo:

- Abra o VSCode.
- Crie um novo arquivo e salve-o como `index.php` na pasta `htdocs`, dentro da pasta de instalação do XAMPP (geralmente localizada em `C:\xampp\htdocs` no Windows ou `/Applications/XAMPP/htdocs` no macOS).
  
## 4. Criar um arquivo básico HTML:5

```
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minha Primeira Página PHP</title>
</head>
<body>
    <h1>Olá Mundo!</h1>
    
</body>
</html>

```

Dentro do arquivo `index.php`, vamos criar a estrutura básica de um documento HTML. Siga os passos abaixo:





## 5. Inserir a tag PHP
Agora, vamos inserir uma tag PHP no arquivo index.php para exibir uma mensagem na página. Siga os passos abaixo:

`<?php  ?>`

## 6. Inserir o comando ECHO
Por fim, inserimos o comando echo dentro da tag PHP para exibir a mensagem na página.

```<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minha Primeira Página PHP</title>
</head>
<body>
    <h1>Olá Mundo!</h1>
    <?php
        echo "Esta é uma página PHP!";
    ?>
</body>
</html>




```

Agora você criou sua primeira página PHP! Você pode acessá-la abrindo um navegador da web e digitando http://localhost/index.php na barra de endereços. Espero que este tutorial tenha sido útil para você começar a explorar o mundo da programação PHP.

# Tutoria 2 - Como criar uma conexão entre o banco de dados mysql e uma pagina php




