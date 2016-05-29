# WebDiarioApp 

### Instalação do Server Side
Antes de instalar este projeto, você deve se certificar de que possui os seguintes sistemas instalados em sua maquina:
- **PHP 5.5.34** ou maior;
- **MySQL** ou equivalente;
- **Servidor Apache** ou equivalente;
- **Composer  1.0.0** ou maior;

Para realizar a instalação do *Server Side* corretamente, você deve realizar os seguintes passos:
> 1 - Clonar o Projeto.

`[seuUsuario@seupc] $ git clone https://github.com/gabrielkras/WebDiarioApp `

> 2 - Navegar até o diretório do framework

`[seuUsuario@seupc] $ cd WebDiarioApp/Server/WebDiario `

> 3 - Execute o **composer** para instalar as dependências do projeto.
ao executar o comando, complete as informações solicitadas referente as configurações do banco de dados. 

`[seuUsuario@seupc] $ composer install`

> 4 - Execute o **console do symfony** com os comandos abaixo para gerar o banco de dados do projeto;

`[seuUsuario@seupc] $ php app/console doctrine:database:create `

`[seuUsuario@seupc] $ php app/console doctrine:schema:create `

> 4 - Vá até o diretorio **web/** e execute o seguinte comando, para iniciar a aplicação caso você não tenha configurado ela para ser iniciada pelo servidor **apache** ou equivalente.

`[seuUsuario@seupc] $ php -S localhost:8000 `

