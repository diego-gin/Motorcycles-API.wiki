# Variáveis de Ambiente

A aplicação utiliza variáveis de ambiente para manter as credenciais do banco de dados e do administrador fora do código-fonte.

## Variáveis Necessárias

| Variável | Descrição |
| --- | --- |
| `DB_PASSWORD` | Senha do usuário local do PostgreSQL |
| `ADMIN_USERNAME` | Nome de usuário utilizado para acessar as funcionalidades de administrador |
| `ADMIN_PASSWORD` | Senha utilizada para autenticar o administrador |

Não armazene senhas ou credenciais reais no repositório.

## IntelliJ IDEA

1. Abra o projeto no IntelliJ IDEA.
2. Acesse **Run → Edit Configurations**.
3. Selecione a configuração da aplicação Spring Boot.
4. Localize **Environment variables**.
5. Adicione as variáveis necessárias:

```text
DB_PASSWORD=your_database_password
ADMIN_USERNAME=your_admin_username
ADMIN_PASSWORD=your_admin_password
```

6. Aplique as alterações e execute a aplicação.

Esses valores estarão disponíveis para o Spring Boot quando a aplicação for iniciada.

## Windows PowerShell

As variáveis também podem ser definidas para a sessão atual do PowerShell:

```powershell
$env:DB_PASSWORD="your_database_password"
$env:ADMIN_USERNAME="your_admin_username"
$env:ADMIN_PASSWORD="your_admin_password"
```

Em seguida, inicie a aplicação:

```powershell
.\mvnw spring-boot:run
```

Essas variáveis estarão disponíveis apenas durante a sessão atual do PowerShell.

## Linux / macOS

Defina as variáveis no terminal:

```bash
export DB_PASSWORD="your_database_password"
export ADMIN_USERNAME="your_admin_username"
export ADMIN_PASSWORD="your_admin_password"
```

Em seguida, inicie a aplicação:

```bash
./mvnw spring-boot:run
```

## Configuração do Spring Boot

As variáveis de ambiente são referenciadas pela configuração da aplicação:

```properties
spring.datasource.password=${DB_PASSWORD}

app.admin.username=${ADMIN_USERNAME}
app.admin.password=${ADMIN_PASSWORD}
```

Dessa forma, as credenciais permanecem fora do código-fonte e não são incluídas acidentalmente nos commits do repositório.