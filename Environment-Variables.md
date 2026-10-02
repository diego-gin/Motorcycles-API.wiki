# Environment Variables

The application uses environment variables to keep database credentials and administrator credentials outside the source code.

## Required Variables

| Variable | Description |
| --- | --- |
| `DB_PASSWORD` | Password for the local PostgreSQL user |
| `ADMIN_USERNAME` | Username used to access administrator features |
| `ADMIN_PASSWORD` | Password used to authenticate the administrator |

Do not store real passwords or credentials in the repository.

## IntelliJ IDEA

1. Open the project in IntelliJ IDEA.
2. Go to **Run → Edit Configurations**.
3. Select the Spring Boot application configuration.
4. Find **Environment variables**.
5. Add the required variables:

```text
DB_PASSWORD=your_database_password
ADMIN_USERNAME=your_admin_username
ADMIN_PASSWORD=your_admin_password
```

6. Apply the changes and run the application.

These values will be available to Spring Boot when the application starts.

## Windows PowerShell

The variables can also be defined for the current PowerShell session:

```powershell
$env:DB_PASSWORD="your_database_password"
$env:ADMIN_USERNAME="your_admin_username"
$env:ADMIN_PASSWORD="your_admin_password"
```

Then start the application:

```powershell
.\mvnw spring-boot:run
```

These variables are available only for the current PowerShell session.

## Linux / macOS

Define the variables in the terminal:

```bash
export DB_PASSWORD="your_database_password"
export ADMIN_USERNAME="your_admin_username"
export ADMIN_PASSWORD="your_admin_password"
```

Then start the application:

```bash
./mvnw spring-boot:run
```

## Spring Boot Configuration

The environment variables are referenced by the application configuration:

```properties
spring.datasource.password=${DB_PASSWORD}

app.admin.username=${ADMIN_USERNAME}
app.admin.password=${ADMIN_PASSWORD}
```

This keeps credentials out of the source code and prevents them from being committed to the repository.