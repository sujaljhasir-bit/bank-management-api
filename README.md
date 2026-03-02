Bank Management REST API

Overview



A Spring Boot backend application that simulates core banking operations such as account creation, balance management, and transaction processing. The project follows a layered architecture and demonstrates REST API design with database integration.



Tech Stack



Java 17



Spring Boot



Spring Data JPA



MySQL / H2



Maven



RESTful API Architecture



Features



Create and manage bank accounts



Deposit and withdraw operations



Retrieve account details



Persistent storage using JPA/Hibernate



Layered architecture (Controller → Service → Repository)



Clean separation of business logic



Architecture



Controller Layer – Handles HTTP requests

Service Layer – Business logic and validations

Repository Layer – Database interaction







Bank Management REST API

Overview



A Spring Boot backend application that simulates core banking operations such as account creation, balance management, and transaction processing. The project follows a layered architecture and demonstrates REST API design with database integration.



Tech Stack



Java 17



Spring Boot



Spring Data JPA



MySQL / H2



Maven



RESTful API Architecture



Features



Create and manage bank accounts



Deposit and withdraw operations



Retrieve account details



Persistent storage using JPA/Hibernate



Layered architecture (Controller → Service → Repository)



Clean separation of business logic



Architecture



Controller Layer – Handles HTTP requests

Service Layer – Business logic and validations

Repository Layer – Database interaction



Sample Endpoints



POST /accounts – Create new account

GET /accounts/{id} – Fetch account details

PUT /accounts/deposit/{id} – Deposit funds

PUT /accounts/withdraw/{id} – Withdraw funds



How to Run



Clone the repository



Configure database in application.properties



Run main application class



Test APIs using Postman



Learning Outcomes



Implemented layered backend architecture



Integrated JPA with relational database



Designed RESTful endpoints following HTTP standards



Applied business logic validation

