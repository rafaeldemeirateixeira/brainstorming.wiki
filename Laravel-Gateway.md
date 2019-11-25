## Sobre o Super Admin
Concentrador de múltiplas aplicações PHP nos modelos MVC e API. A expectativa é atender a necessidade de integração de aplicações em suas diversas arquiteturas, possibilitando por exemplo, a integração de aplicações genéricas com o framework Laravel, ou uma aplicação Laravel com outra aplicação Laravel.

### Requisitos desejados

#### 1 - Multi Tenant
Seguir o modelo de aplicação com multi bases de dados. Penso que em casos de dados não sensíveis os mesmos podem ser registrados em uma base de dados unificada. Exemplos:
* Cadastro de usuários;
* Dados de autenticação e perfis de acesso;
* Parametrizações do ambiente do cliente;
* Avalizar dentro das regras do proseleta quais dados podem ser unificados;

#### 2 - Configurações dos clientes:
Todas as informações que se refere as configurações do sistema, tais como, conexão com a base de dados, parametrizações do sistema dentro das regras do negócio e informações cadastrais básicas.

* As informações de cadastro de base de dados devem ser determinantes para se estabelecer uma conexão com os principais SGDB's do mercado. O fato de se utilizar o Laravel Framework, abre a possibilidade da utilização de variados SGDB's(MySql, PgSql, ...), tornando possível que cada cliente, de uma forma simples, use um SGDB's particular, desde que se use o Eloquent(ORM);
* Informações básicas dos clientes. Ex: Razão social, documentação, contatos, imagens, etc.
* Dados de SMTP;

#### 2 - Gerenciamento de rotas
#### 3 - Autenticação dos clientes
#### 4 - Migrações da base de dados
#### 5 - Jobs
####