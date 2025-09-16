# Arquitetura

O desenvolvimento do sistema será baseado no modelo de arquitetura em três camadas (3-Tier Architecture), garantindo uma separação clara entre as responsabilidades do sistema. As camadas são:

### Camada de Apresentação (Frontend)
Será desenvolvida utilizando HTML, CSS e JavaScript, com o objetivo de oferecer uma interface simples, intuitiva e responsiva, propondo aos usuários uma navegação e visualização clara dos medicamentos e produtos próximos ao vencimento, em paralelo, utilizaremos bibliotecas como apoio, com uma forte presença do Bootstrap.

### Camada de Negócio (Backend)
Será implementada em Java, utilizando o framework Spring Boot, que fornece recursos para criação de APIs RESTful, injeção de dependência, gerenciamento de rotas e integração com o banco de dados. Essa camada será responsável pelas regras de negócio, como autenticação de usuários (indústrias e farmácias), cadastro e atualização de produtos, controle das datas de validade e destaque de produtos gratuitos ou com desconto.

### Camada de Dados (Banco de Dados)
O PostgreSQL será o sistema de gerenciamento de banco de dados utilizado, por ser uma solução robusta, relacional e de código aberto. Ele armazenará todas as informações da plataforma, como dados de usuários, produtos, categorias e datas de vencimento. A comunicação entre backend e banco de dados será feita por meio do Spring Data JPA, que simplifica a criação de consultas e mapeamento objeto-relacional.

<br> </br>
# Ferramentas

### Linguagens de Programação
* HTML, CSS e JavaScript (Frontend);
* Java (Backend).

### Frameworks e Bibliotecas
* Spring Boot: desenvolvimento do backend e APIs REST;
* Spring Security: autenticação e autorização;
* Spring Data JPA / Hibernate: integração com o banco de dados;
* Lombok: redução de código repetitivo no backend;
* Bootstrap ou TailwindCSS: estilização e responsividade no frontend.

### Banco de Dados
* PostgreSQL: armazenamento das informações da aplicação.

### Ferramentas de Apoio
* Git/GitHub: controle de versão e colaboração;
* Postman/Insomnia: testes de APIs;
* JUnit: testes automatizados no backend.
