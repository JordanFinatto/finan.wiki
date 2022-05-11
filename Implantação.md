IDE:
- Apache NetBeans 12.0

Base do projeto:
- Spring Boot
- - Utilizar "Spring Boot start" para criar o projeto
- - - Project: Maven Project; Spring Boot: 2.6.7; Packaging: Jar;  Java: 11
- - - - Dependências: MySQL Driver, Flyway Migration, Spring Web

Banco:
- MySQL Community Server 8.0.29
- - Criar database "finan"
- - - Executar scriptBD.sql, disponível nos arquivos do projeto

Bibliotecas:
- mysql-connector-java.jar (8.0.29)
- - Adicionar como arquivo JAR nas bibliotecas do projeto

Servidor web Java:
- Apache Tomcat 9.0.62
- - Instalar e garantir que esteja rodando na porta 8080, através da URL: "localhost:8080"

Migrations:
- Flyway Migration para MySQL

Framework front-end:
- Bootstrap
