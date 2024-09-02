---

# Caderno PHP e Banco de Dados do Prof. Edney

## Tutoriais

- [Tutorial 1: Olá Mundo PHP](#tutorial-1-ola-mundo-php)
- [Tutorial 2: Conexão com Banco de Dados MySQL em PHP](#tutorial-2---conexao-com-banco-de-dados-mysql-em-php)
- [Tutorial 3: Fazendo uma Consulta (Ler) no Banco de Dados MySQL](#tutorial-3---fazendo-uma-consulta-ler-no-banco-de-dados-mysql)
- [Tutorial 4: Revisão Banco de Dados](#tutorial-4---revisao-banco-dados)
- [Tutorial 5: Criando uma Urna Digital com PHP e MySQL](#tutorial-5-criando-uma-urna-digital-com-php-e-mysql)

---

# Tutoria 1: Olá Mundo PHP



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

# Tutorial 2 - Conexão com Banco de Dados MySQL em PHP

Neste tutorial, você aprenderá como estabelecer uma conexão com um banco de dados MySQL usando PHP. Este é um passo essencial ao desenvolver aplicativos da web que exigem acesso a dados armazenados em um banco de dados.

Pré-requisitos
Um servidor web local ou remoto configurado com PHP e MySQL.
Conhecimento básico de SQL e PHP.
Passos:
## 1. Crie um banco de dados MySQL
Se você já tem um banco de dados MySQL configurado, pode pular para o próximo passo. Caso contrário, você pode criar um banco de dados usando uma ferramenta como o phpMyAdmin ou executando comandos SQL diretamente no MySQL.

Tabela Agenda no banco de dados escola: https://github.com/profedney/cadernophpedb/blob/main/agenda.sql

```
CREATE DATABASE escola;
```

## 2. Crie uma tabela (opcional)
Se desejar, você pode criar uma tabela no banco de dados para testar a conexão. Aqui está um exemplo simples de como criar uma tabela:

```
USE escola;

CREATE TABLE alunos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100),
    idade INT,
    curso VARCHAR(100)
);

```

## 3. Escreva o código PHP para conexão
Agora, vamos escrever o código PHP para conectar-se ao banco de dados. Você pode usar o seguinte código como ponto de partida:

```
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Conexão com Banco de Dados</title>
</head>
<body>
    <?php
    // Variáveis de conexão
    $servidor = "localhost";
    $usuario = "seu_usuario"; // Substitua pelo nome de usuário do seu banco de dados
    $senha = "sua_senha"; // Substitua pela senha do seu banco de dados
    $nomedb = "escola";

    // Conexão
    $conn = new mysqli($servidor, $usuario, $senha, $nomedb);

    // Checa conexão
    if ($conn->connect_error) {
        die("Conexão falhou: " . $conn->connect_error);
    }
    echo "Conectado ao banco de dados" . "<br>";
    ?>
</body>
</html>

```

Arquivo de exemplo: https://github.com/profedney/cadernophpedb/blob/main/index.php

Substitua "seu_usuario" e "sua_senha" pelos valores corretos do seu banco de dados.

## 4. Teste a conexão
Salve este código em um arquivo com extensão .php e coloque-o em seu servidor web. Acesse o arquivo em um navegador e você verá uma mensagem indicando se a conexão foi bem-sucedida ou não.

Conclusão
Neste tutorial, você aprendeu como criar uma conexão entre uma página PHP e um banco de dados MySQL. Esta é uma habilidade fundamental para desenvolver aplicativos da web que interagem com dados armazenados em um banco de dados. Experimente expandir este tutorial adicionando operações de consulta, inserção, atualização e exclusão para manipular dados no banco de dados.

## Tutorial 3 - Fazendo uma consulta (Ler) no banco de dados mysql

### 1 - Para criar uma consulta no banco de dados MySQL usando PHP, 

você precisa seguir alguns passos básicos. Aqui está um tutorial simples:

* Veja se ja existe o banco de dados, caso contrario crie um seguindo as orientações do tutorial 1 e 2
* Verifique a existencia de uma tabela para fazer a consulta


### 2 - Conexão com o banco de dados: 

Crie um arquivo chamado conecta.php para lidar com a conexão ao banco de dados. Aqui está um exemplo de como você pode fazer isso:


```
<?php
//variaveis de conexão
$servidor="localhost";
$usuario="escola";
$senha="123";
$nomedb="escola";
//conexão
$conn= new mysqli($servidor, $usuario, $senha, $nomedb);
//checa conexão
if ($conn->connect_error){
    die("Conexao falhou: " . $conn->connect_error);
}
echo"Conectado ao banco de dados"."<br>";

?>

```
### 3 - Consulta ao banco de dados: 

Agora, vamos criar um arquivo PHP para executar a consulta e exibir os resultados. Você já tem o esboço disso no arquivo que você compartilhou. Aqui está o código completo:

```
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Conexão com banco de Dados</title>
</head>
<body>
    <?php
    // Teste do PHP
    echo "PHP funcionando!<br>";

    // Inclui o arquivo de conexão
    include 'conecta.php';

    // Consulta ao banco de dados
    $sql = "SELECT * FROM agenda";
    $result = $conn->query($sql);

    if ($result->num_rows > 0) {
        // Exibe os dados de cada linha
        while ($row = $result->fetch_assoc()) {
            echo "ID: " . $row["id"] . " - Nome: " . $row["nome"] . " " . $row["sobrenome"] . "<br>";
        }
    } else {
        echo "0 resultados";
    }
    $conn->close(); // Fecha a conexão
    ?>
</body>
</html>

```
Agora, quando você acessar esse arquivo em um navegador da web, ele deverá exibir os dados da tabela "agenda" do seu banco de dados MySQL. Certifique-se de ajustar as credenciais de conexão no arquivo conecta.php conforme necessário.

## Tutorial 4 - Revisão Banco Dados

### 1 - Verifique se o servidor MySql está instalado e rodando.

Veja se o MYSQL está rodando, caso contrario poderá usar o XAMPP para fazer os testes. 
* Baixe e instale o XAMPP
* Digite no navegador: 

`http://localhost/`

* Selecione no menu phpmyadmin
* Clique em SQL para executar as instruções SQL

### 2 - Criar banco de dados

Para criar um banco de dados chamado escola2 use o comando abaixo:

`CREATE DATABASE escola2;`

### 3 - Criar tabela agenda

Para criar a tabela agenda no banco de dados use o comando baixo:

```
USE escola2;
CREATE TABLE agenda (id INT AUTO_INCREMENT PRIMARY KEY, nome VARCHAR(50), telefone VARCHAR(20));

```
### 4 - Inserindo dados na tabela

Podemos inserir todos os 3 dados na tabela simultaneamente, para isso separamos cada registro por uma virgula, como no exemplo abaixo:

```

INSERT INTO agenda (nome, telefone) 
VALUES ('Fulano','123456789'),
('Ciclano','234567891'),
('Beltrano de tal', '345678912');

```


# Tutorial 5: Criando uma Urna Digital com PHP e MySQL

## 1. Criação do Banco de Dados

Para começar, você deve criar um banco de dados chamado `eleicao` no MySQL. Execute o seguinte comando:

```sql
CREATE DATABASE eleicao;
```

## 2. Criação da Tabela de Votos

Depois de criar o banco de dados, selecione-o e crie a tabela `voto` com a estrutura desejada:

```sql
USE eleicao;

CREATE TABLE voto (
    id INT AUTO_INCREMENT PRIMARY KEY,
    candidato VARCHAR(50),
    data_voto TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Aqui está a explicação das colunas:
- `id`: Identificador único para cada voto, configurado para auto incremento.
- `candidato`: Nome do candidato em formato de texto.
- `data_voto`: Data e hora em que o voto foi registrado, com valor padrão para o momento atual.

## 3. Inserção de Votos

Para inserir um voto na tabela, utilize o seguinte comando SQL:

```sql
INSERT INTO voto (candidato) VALUES ('Candidato X');
```

Se o voto for para um candidato nulo, você pode usar:

```sql
INSERT INTO voto (candidato) VALUES (nulo);
```

## 4. Consulta de Votos

Para consultar a quantidade de votos recebidos por cada candidato, execute:

```sql
SELECT candidato, COUNT(*) AS total_votos
FROM voto
GROUP BY candidato;
```

Isso exibirá a lista de candidatos junto com a contagem total de votos recebidos por cada um.

---







