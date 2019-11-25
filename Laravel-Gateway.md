## Sobre o Super Admin
Concentrador de múltiplas aplicações PHP nos modelos MVC e API. A expectativa é atender a necessidade de integração de aplicações em suas diversas arquiteturas, possibilitando por exemplo, a integração de aplicações genéricas com o framework Laravel, ou uma aplicação Laravel com outra aplicação Laravel.

### 1 - Multi Tenant
Seguir o modelo de aplicação com multi bases de dados. Penso que em casos de dados não sensíveis os mesmos podem ser registrados em uma base de dados unificada. Exemplos:
* Cadastro de usuários;
* Dados de autenticação e perfis de acesso;
* Parametrizações do ambiente do cliente;
* Avalizar dentro das regras do sistema quais dados podem ser unificados;

### 2 - Configurações dos clientes:
Todas as informações que se refere as configurações do sistema, tais como, conexão com a base de dados, parametrizações do sistema dentro das regras do negócio e informações cadastrais básicas.

* As informações de cadastro de base de dados devem ser determinantes para se estabelecer uma conexão com os principais SGDB's do mercado. O fato de se utilizar o Laravel Framework, abre a possibilidade da utilização de variados SGDB's(MySql, PgSql, ...), tornando possível que cada cliente, de uma forma simples, use um SGDB's particular, desde que se use o Eloquent(ORM);
* Informações básicas dos clientes. Ex: Razão social, documentação, contatos, imagens, etc.
* Dados de SMTP;

### 3 - Gerenciamento de rotas
Possibilitar a integração de múltiplas aplicações, desde que atendidas as necessidades do item de número 4. No cenário futuro de médio prazo onde duas versões do sistema(v1 e v2) coexistirão de forma transparente tem-se a necessidade parametrizar o recuso por cliente, tendo em vista que a mudança de versão será opcional em alguns casos.

Em curto prazo existe a necessidade do desenvolvimento de uma integração que permita a mudança parcial da v1 para a v2, como resultado disso, o cliente navegará de forma transparente entre as duas versões do sistema, até que o processo de desenvolvimento da v 2 alcance sua plenitude em depara com a v1.

### 4 - Autenticação dos clientes
Possibilitar a autenticação única entre os sistemas

### 5 - Migrações da base de dados
Gerenciamento das alterações da estrutura da base de dados. É necessário garantir a integridade da estrutura e dados sistêmicos entre as múltiplas bases de dados.

### 6 - Jobs
Rotinas e processo que serão executados em background.

Nesse contexto existe algumas particularidades inerentes a linguagem PHP que não é capaz de realizar processamento paralelo e/ou multithreading, sendo necessária a aplicação do gerenciamento da fila de processos para que não ocorra gargalos de execução, gerando demora por empilhamento de processos.

Uma solução para isso é a implementação de serviços para resolverem as demandas que exigem maior poder de processamento computacional e o desacoplamento da aplicação principal. Com isso torna-se possível a conteinerização do serviço para processamento paralelo. Esse modelo também resolve a limitação do processamento de filas dos jobs.