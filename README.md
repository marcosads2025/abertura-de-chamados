# Sistema de Abertura de Chamados

API REST em Java/Spring Boot para gerenciamento de solicitações de suporte técnico (Service Desk): cadastro de usuários, abertura e acompanhamento de chamados e comentários.

## Stack

- **Java 17**
- **Spring Boot 3.5.3**
- **Spring Data JPA / Hibernate** — persistência de dados
- **H2 Database** — banco em memória (`jdbc:h2:mem:abertura_chamados`)
- **Spring Validation** — validação de entrada
- **Lombok** — redução de código boilerplate
- **JUnit 5, Mockito e MockMvc** — testes
- **Maven** — gerenciamento de dependências e build

> Observação: o `pom.xml` também inclui o driver do PostgreSQL, mas nenhuma configuração em `src/main/resources/application.properties` aponta para ele — o banco efetivamente usado hoje é o H2 em memória.

## Como rodar

### Pré-requisitos

- Java 17 ou superior
- Maven 3.6+ (ou use o wrapper `./mvnw`, já incluído no repositório)

### Local

```bash
# Clone o repositório
git clone https://github.com/marcosads2025/abertura-de-chamados.git
cd abertura-de-chamados

# Execute com o Maven Wrapper
./mvnw spring-boot:run

# Ou empacote e execute o jar
./mvnw clean package
java -jar target/abertura_de_chamados-0.0.1-SNAPSHOT.jar
```

A aplicação inicia na porta `8080`.

### Com Docker

```bash
docker build -t abertura-de-chamados .
docker run -p 8080:8080 abertura-de-chamados
```

> O projeto usa H2 em memória, por isso não há `docker-compose.yml` com banco de dados: os dados existem apenas enquanto a aplicação está em execução.

### Console H2

- URL: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:abertura_chamados`
- Usuário: `sa`
- Senha: (deixar em branco)

## Endpoints

### Usuários

| Método | Endpoint | Descrição |
| ------ | -------- | --------- |
| POST | `/usuarios` | Cadastra um usuário (201 Created) |
| GET | `/usuarios` | Lista todos os usuários |

### Chamados

| Método | Endpoint | Descrição |
| ------ | -------- | --------- |
| POST | `/chamados` | Abre um chamado |
| GET | `/chamados` | Lista todos os chamados |
| GET | `/chamados/{id}` | Busca um chamado por ID |
| DELETE | `/chamados/{id}` | Exclui um chamado |

### Comentários

| Método | Endpoint | Descrição |
| ------ | -------- | --------- |
| POST | `/comentarios/chamado/{id}` | Adiciona um comentário a um chamado |

### Exemplos

```bash
# Criar usuário
curl -X POST http://localhost:8080/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome": "João da Silva", "email": "joao@email.com", "senha": "123456"}'

# Abrir chamado
curl -X POST http://localhost:8080/chamados \
  -H "Content-Type: application/json" \
  -d '{"titulo": "Impressora não imprime", "descricao": "A impressora do setor financeiro parou de responder.", "prioridade": "ALTA", "usuarioId": 1}'

# Adicionar comentário a um chamado
curl -X POST http://localhost:8080/comentarios/chamado/1 \
  -H "Content-Type: application/json" \
  -d '{"texto": "Verificando o problema.", "usuarioId": 1}'
```

## Modelo de dados

- **Usuario** — `id`, `nome`, `email`, `senha`, `role` (`ADMIN`, `USUARIO`), `ativo`, `dataCadastro`
- **Chamado** — `id`, `titulo`, `descricao`, `status` (`ABERTO`, `EM_ANDAMENTO`, `FINALIZADO`), `dataAbertura`, `dataFechamento`, `usuario`
- **Comentario** — `id`, `texto`, `dataComentario`, `chamado`
- **Prioridade** (`BAIXA`, `MEDIA`, `ALTA`) — informada na abertura do chamado

Um usuário pode ter vários chamados; um chamado pode ter vários comentários.

## Testes

```bash
./mvnw test
```

O projeto tem dois arquivos de teste:

- `AberturaDeChamadosApplicationTests` — teste padrão de contexto (`contextLoads()`), que verifica se a aplicação sobe.
- `UsuarioControllerTest` (`src/test/java/com/eventoapp/abertura_de_chamados/controller/`) — teste de controller com `@WebMvcTest` e MockMvc, com o `UsuarioService` mockado (`@MockitoBean`). Cobre:
  - `POST /usuarios` — retorna 201 com o usuário criado;
  - `GET /usuarios` — retorna 200 com a lista de usuários.

Não há testes de service ou de integração. Ampliar a cobertura é um dos próximos passos do projeto.

## Estrutura do projeto

```
src/main/java/com/eventoapp/abertura_de_chamados/
├── controller/     # REST Controllers (UsuarioController, ChamadoController, ComentarioController)
├── service/        # Regras de negócio (UsuarioService, ChamadoCriar, ComentarioService)
├── repository/     # Acesso a dados com Spring Data JPA
├── entity/         # Entidades JPA (Usuario, Chamado, Comentario)
├── dto/            # Data Transfer Objects
├── exception/      # Exceção de regra de negócio
└── unums/          # Enums (Prioridade, Role, StatusChamado)
```

A aplicação segue arquitetura em camadas:

```
Controller
    ↓
Service
    ↓
Repository
    ↓
Banco de dados (H2)
```

## Integração contínua

O workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) executa `mvn -B test` com JDK 17 a cada push e pull request para a branch `main`.

## Melhorias futuras

- Spring Security e autenticação JWT
- Swagger/OpenAPI
- Paginação e filtros
- Testes de integração e de service
- Persistência em banco externo (PostgreSQL) com Docker Compose
- Deploy em cloud

## Autor

**José Marcos da Silva** — Desenvolvedor Back-End Java em formação, focado em Java, Spring Boot, APIs REST e testes automatizados.

- GitHub: https://github.com/marcosads2025
- LinkedIn: https://www.linkedin.com/in/marcosdevjr
