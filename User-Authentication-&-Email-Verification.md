## Table of Contents
0. Application Usage
    - 0.1 Using the pgAdmin Interface
    - 0.2 Running and Accessing the .NET and React Application
    - 0.3 Logging in with a Test Account
    - 0.4 Creating Your Own Account
1. Introduction
2. Technologies
3. Setting Up the .NET Backend
4. Setting Up Docker Compose with PostgreSQL and pgAdmin
    - 4.1 Downloading Images
    - 4.2 Creating the docker-compose.yml File
    - 4.3 Starting the Container
    - 4.4 Configuring the Database Connection
5. Setting Up the React Frontend
6. Implementing User Authentication
7. Implementing E-mail Verification
8. Troubleshooting
9. Conclusion

## 0. Application Usage
This section describes how to use the application after setup:

### 0.1 Using the pgAdmin Interface
If you do not already have a PostgreSQL server image and a pgAdmin4 image, run the following commands in PowerShell:
```
docker pull postgres
docker pull dpage/pgadmin4
```
To start the container, run "docker-compose up -d" in PowerShell. You must be in the directory where your **docker-compose.yml** file is located.

**Note:** Docker Desktop must be running for the container to function; otherwise, you cannot access pgAdmin or the server.

Access http://localhost:5050/ in your web browser to log in to pgAdmin. Use the credentials specified in your docker-compose file:

![pgAdmin login](https://github.com/user-attachments/assets/c773237f-c3ec-4e90-9d7d-207408ce89fe)

To connect the server to pgAdmin, follow these steps:

1. Click "Add New Server."
2. In **General**, enter a name for the database panel.
3. In **Connection**, enter the following:
    - Host name/address: my-postgres-db
    - Port: 5432
    - Maintenance database: postgres
    - Username: borgertinget
    - Password: borgertinget123
4. Click "Save"

The "Users" table can be found under Databases -> borgertinget -> Schemas -> public -> Tables.

## 0.2 Running and Accessing the .NET and React Application
You need to open two terminal windows.

In one terminal, navigate to the "backend" folder and run:
```
dotnet run
```

In the other terminal, navigate to the "frontend" folder and run:
```
npm run dev
```

**Note:** If you encounter an error regarding disabled scripts, run the following command in PowerShell **as Administrator**:
```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```
This allows locally created scripts to run. You can now access the website at http://localhost:5173/ and Swagger at http://localhost:5218/swagger/.

## 0.3 Logging in with a Test Account
On the login page, use the following user information:
* E-mail/Username: "dev@testing.com" / "dev"
* Password: "Dev12345"

## 0.4 Creating Your Own Account
On the login page:
1. Click "here."
2. Enter valid user information.
    * The password must be at least 8 characters long, contain at least one uppercase letter, and one number.
3. Click "Create Account" and wait for a success message.
4. Check your email for a verification message from borgertinget.
5. Click the verification link.
6. You can now log in.

## 1. Introduction
This documentation describes the complete implementation of user authentication and email verification in our .NET/React application. The solution includes a Docker Compose setup with PostgreSQL and pgAdmin.

## 2. Technologies
* .NET 9+
* React 18+
* PostgreSQL 14
* pgAdmin 4
* Docker + Docker Compose
* MailKit + MimeKit

## 3. Setting Up the .NET Backend
A .NET 9.0 project is already created. Inside the folder containing the .csproj file, add the following packages:
```
dotnet add package BCrypt.Net-Next
dotnet add package MailKit
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package Microsoft.AspNetCore.OpenApi
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Swashbuckle.AspNetCore
```
A brief explanation of these packages:
* BCrypt is used for hashing and validating passwords.
* MailKit is an email client used for sending/receiving emails.
* JwtBearer enables JWT token authentication (see section 6 on user authentication).
* OpenAPI provides Swagger documentation (used during development).
* EntityFrameworkCore(.*) is used for database operations.
    * EntityFrameworkCore.PostgreSQL allows integration between EF Core and PostgreSQL databases.
* Swashbuckle.AspNetCore enables API endpoint testing through an interactive UI.

## 4. Setting Up Docker Compose with PostgreSQL and pgAdmin
### 4.1 Downloading Images
Run the following commands in PowerShell to download images for PostgreSQL and pgAdmin:
```
docker pull postgres
docker pull dpage/pgadmin4
```

### 4.2 Creating the docker-compose.yml File
A single Docker container will contain two images: the PostgreSQL server and the pgAdmin panel:
```
services:
  db:
    image: postgres:14
    container_name: my-postgres-db
    restart: always
    environment:
      POSTGRES_USER: borgertinget
      POSTGRES_PASSWORD: borgertinget123
      POSTGRES_DB: borgertinget
    ports:
      - "5432:5432"

  pgadmin:
    image: dpage/pgadmin4
    container_name: my-pgadmin
    restart: always
    environment:
      PGADMIN_DEFAULT_EMAIL: borgertinget@admin.com
      PGADMIN_DEFAULT_PASSWORD: admin123
    ports:
      - "5050:80"
```
### 4.3 Starting the Container
To start the container, run "docker-compose up -d" in the terminal.

**Note:** Docker Desktop must be running for the container to function; otherwise, you cannot access pgAdmin or the server. See section 0.1 for documentation on connecting PostgreSQL and pgAdmin.

### 4.4 Configuring the Database Connection
In your .NET project, add the following to "appsettings.json":
```
"ConnectionStrings": {
      "DefaultConnection": "Host=localhost;Port=5432;Database=borgertinget;Username=borgertinget;Password=borgertinget123"
    },
```
In Program.cs, establish the connection between the PostgreSQL server and .NET:
```
using Microsoft.EntityFrameworkCore;
(...)
builder.Services.AddDbContext<DataContext>(options => options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));
(...)
```
## 5. Setting Up the React Frontend
**Note:** If you encounter an error stating "running scripts is disabled" while setting up or running your React project, execute the following command:
```
Set-ExecutionPolicy Unrestricted -Scope Process
```

In the root directory, run the following command in the terminal:
```
npm create vite@latest frontend --template react
```
Follow the setup instructions:
* Select React as the framework.
* Choose TypeScript as the variant.

Inside the "frontend" folder, run the following commands in the terminal:
```
npm install
npm install axios react-router-dom
npm run dev
```
You can now access the website at http://localhost:5173/

## 6. Implementing User Authentication
### 6.1 Setting up the "Users" table
Create a folder "Models" which is to be used for designing the tables for the database. In a file "User.cs", create the class "User":
```
namespace backend.Models
{
    public class User
    {
        public int Id { get; set; }

        public string Email { get; set; } = null!;
        public string UserName { get; set; } = null!;
        public string PasswordHash { get; set; } = null!;
        public bool IsVerified { get; set; } = false;
        public string? VerificationToken { get; set; }
    }
}
```
Create another folder "Data" which stores files for creating new tables for the database. For now we can use a hardcoded dev user to skip registration and verification. In a file "DataContext.cs", insert the following:
```
using Microsoft.EntityFrameworkCore;
using backend.Models;

namespace backend.Data;

public class DataContext : DbContext
{
    public DataContext(DbContextOptions<DataContext> options) : base(options)
    {
    }

    public DbSet<User> Users { get; set; } = null!;

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Hardcoded user for testing purposes
        var id = 1;
        var email = "dev@testing.com";
        var username = "dev";
        var password = BCrypt.Net.BCrypt.HashPassword("Dev12345");

        modelBuilder.Entity<User>().HasData(new User
        {
            Id = id,
            Email = email,
            UserName = username,
            PasswordHash = password,
            IsVerified = true,
            VerificationToken = null
        });
    }
}
```

Now run:
```
dotnet ef migrations add <choose a name for your migration>
dotnet ef database update
```

**Note:** Your docker container with your PostgreSQL image **HAS** to be running in order to update the database with your migrations!

Inside pgAdmin (http://localhost:5050/) the "Users" table should now be available at Databases -> borgertinget -> Schemas -> public -> Tables.

To see if the dev object has been inserted into the database, right-click on the table -> Scripts -> SELECT Script. Execute the script and you should see the following:

![pdAdmin_devUser](https://github.com/user-attachments/assets/ee196570-e71f-49e5-8dfd-816087d71b5e)

### 6.2 Controllers for login and registration
In this section we will create our controllers for user registration and login. We will also create DTO's so the data transferring only contains the necessary data.

Create a folder "DTO" and store two files inside it: LoginDTO.cs and RegisterUserDTO.cs:

```
public class LoginDto
{
    public string EmailOrUsername { get; set; }
    public string Password { get; set; }
}
```

```
using System.ComponentModel.DataAnnotations;

namespace backend.DTOs
{
    public class RegisterUserDto
    {
        [Required(ErrorMessage = "Brugernavn er påkrævet")]
        public string Username { get; set; }

        [Required(ErrorMessage = "Email er påkrævet")]
        [EmailAddress(ErrorMessage = "Email er ikke gyldig")]
        public string Email { get; set; }

        [Required(ErrorMessage = "Password er påkrævet")]
        [RegularExpression(
            pattern: @"^(?=.*[A-Z])(?=.*[a-z])(?=.*\d).{8,}$",
            ErrorMessage = "Kodeordet skal have mindst 8 tegn, mindst én stor og én lille bogstav, samt mindst ét tal")]
        public string Password { get; set; }
    }
}
```

In RegisterUserDTO.cs, we can specify requirements for the e-mail and password. In our case:
* E-mail should be in an e-mail format (obviously)
* Password shall have at least 8 characters with at least one uppercase letter, one lowercase letter, and one number

## 7. Implementing E-mail Verification
## 8. Troubleshooting
## 9. Conclusion