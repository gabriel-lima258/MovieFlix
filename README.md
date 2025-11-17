# Movieflix API

API REST desenvolvida em Spring Boot para gerenciamento de filmes, gêneros e avaliações. Sistema completo com autenticação OAuth2 e controle de acesso baseado em roles.

## 📋 Sobre o Projeto

Movieflix é uma API REST que permite:
- Consultar filmes com paginação e filtro por gênero
- Visualizar detalhes de filmes
- Gerenciar gêneros de filmes
- Criar e visualizar avaliações de filmes
- Autenticação e autorização com OAuth2

## 🛠️ Tecnologias Utilizadas

- **Java 21**
- **Spring Boot 3.4.4**
- **Spring Security** com OAuth2 Authorization Server e Resource Server
- **Spring Data JPA**
- **H2 Database** (banco em memória para desenvolvimento/testes)
- **Maven** (gerenciamento de dependências)
- **JUnit 5** (testes)

## 📦 Dependências Principais

- `spring-boot-starter-web` - API REST
- `spring-boot-starter-data-jpa` - Persistência de dados
- `spring-boot-starter-security` - Segurança
- `spring-security-oauth2-authorization-server` - Servidor de autorização OAuth2
- `spring-boot-starter-oauth2-resource-server` - Servidor de recursos OAuth2
- `spring-boot-starter-validation` - Validação de dados
- `h2` - Banco de dados em memória

## 🚀 Como Executar

### Pré-requisitos

- Java 21 ou superior
- Maven 3.6+ (ou use o wrapper `mvnw` incluído)

### Executando a Aplicação

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd Movieflix
```

2. Execute a aplicação usando Maven:
```bash
./mvnw spring-boot:run
```

Ou usando o wrapper do Windows:
```bash
mvnw.cmd spring-boot:run
```

3. A aplicação estará disponível em `http://localhost:8080`

### Configuração

As configurações podem ser ajustadas através de variáveis de ambiente ou no arquivo `application.properties`:

- `APP_PROFILE` - Perfil ativo (padrão: `test`)
- `CLIENT_ID` - ID do cliente OAuth2 (padrão: `myclientid`)
- `CLIENT_SECRET` - Secret do cliente OAuth2 (padrão: `myclientsecret`)
- `JWT_DURATION` - Duração do token JWT em segundos (padrão: `86400`)
- `CORS_ORIGINS` - Origens permitidas para CORS (padrão: `http://localhost:3000,http://localhost:5173`)

## 📚 Estrutura do Projeto

```
src/
├── main/
│   ├── java/com/devsuperior/movieflix/
│   │   ├── config/              # Configurações de segurança e OAuth2
│   │   ├── controllers/         # Controllers REST
│   │   ├── dto/                 # Data Transfer Objects
│   │   ├── entities/            # Entidades JPA
│   │   ├── repositories/        # Repositórios Spring Data
│   │   ├── services/            # Lógica de negócio
│   │   └── projections/         # Projeções para consultas customizadas
│   └── resources/
│       ├── application.properties
│       └── import.sql           # Script de inicialização do banco
└── test/                        # Testes automatizados
```

## 🔐 Autenticação e Autorização

A API utiliza OAuth2 com dois tipos de usuários:

- **VISITOR** - Pode visualizar filmes e gêneros
- **MEMBER** - Pode visualizar filmes, gêneros e criar avaliações

### Obter Token de Acesso

Para obter um token de acesso, faça uma requisição POST para `/oauth2/token`:

```bash
curl -X POST http://localhost:8080/oauth2/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password" \
  -d "username=seu-email@example.com" \
  -d "password=sua-senha" \
  -u "myclientid:myclientsecret"
```

### Usar o Token

Inclua o token nas requisições subsequentes:

```bash
curl -X GET http://localhost:8080/movies \
  -H "Authorization: Bearer SEU_TOKEN_AQUI"
```

## 📡 Endpoints da API

### Movies

- `GET /movies` - Lista todos os filmes (com paginação e filtro opcional por gênero)
  - Query params: `genreId` (opcional), `page`, `size`, `sort`
  - Acesso: Público

- `GET /movies/{id}` - Busca filme por ID com detalhes completos
  - Acesso: VISITOR ou MEMBER

### Genres

- `GET /genres` - Lista todos os gêneros
  - Acesso: VISITOR ou MEMBER

### Reviews

- `POST /reviews` - Cria uma nova avaliação
  - Body: `{ "text": "...", "movieId": 1 }`
  - Acesso: MEMBER apenas

### Users

- `GET /users/profile` - Retorna o perfil do usuário autenticado
  - Acesso: VISITOR ou MEMBER

## 🧪 Testes

Execute os testes com:

```bash
./mvnw test
```

Os testes incluem:
- Testes de integração dos controllers
- Testes unitários das entidades

## 🗄️ Banco de Dados

O projeto utiliza H2 Database em memória para desenvolvimento e testes. O banco é inicializado automaticamente com dados do arquivo `import.sql`.

Para acessar o console do H2 durante a execução:
- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: (vazio)

## 📝 Modelo de Dados

### Entidades Principais

- **Movie** - Filmes com título, subtítulo, ano, sinopse, imagem e gênero
- **Genre** - Gêneros de filmes
- **Review** - Avaliações de filmes feitas por usuários
- **User** - Usuários do sistema com autenticação
- **Role** - Papéis de usuário (VISITOR, MEMBER)

## 🔧 Desenvolvimento

### Perfis de Execução

- **test** - Perfil padrão com H2 em memória
- Configure outros perfis conforme necessário

### CORS

Por padrão, a API aceita requisições de:
- `http://localhost:3000`
- `http://localhost:5173`

Configure outras origens através da variável `CORS_ORIGINS`.

## 📄 Licença

Este projeto foi desenvolvido como parte de um curso/desafio da DevSuperior.

## 👨‍💻 Autor

Desenvolvido como parte do projeto Movieflix.

