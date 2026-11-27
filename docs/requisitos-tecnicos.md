# Requisitos técnicos

## Backend

Obrigatório: Java, Spring Boot, API REST, banco relacional, JPA/Hibernate, Swagger/OpenAPI e testes unitários (JUnit 5) e de integração.

Utilize JPA/Hibernate para persistência e SQL nativo em consultas específicas, escolhendo onde seu uso faz sentido para a solução.
Organize a aplicação seguindo o padrão MVC (Model-View-Controller), com separação entre modelo, apresentação e controle. Use outros padrões de projeto quando fizerem sentido.

## Frontend

Linguagem e framework livres. A interface deve permitir cadastro e login, gerenciar eventos, participantes, categorias, itens e contribuições conforme as permissões do usuário, além de mostrar as restrições alimentares dos participantes.

## Execução e testes

Inclua `docker-compose.yml` para iniciar frontend, backend e banco. Documente no README como executar a aplicação e os testes. Inclua testes relevantes no frontend; as ferramentas são livres.
