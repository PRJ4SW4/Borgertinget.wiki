## Indholdsfortegnelse
0. Anvendelse af applikation
    - 0.1 Anvendelse af pgAdmin interface
    - 0.2 Kør og tilgå .NET- og React-applikation
    - 0.3 Login med testkonto
    - 0.4 Opret egen konto
1. Introduktion
2. Teknologier
3. Opsætning af .NET backend
4. Opsætning af Docker Compose med PostgreSQL og pgAdmin
    - 4.1 Hent images
    - 4.2 Oprettelse af docker-compose.yml
    - 4.3 Start af containeren
    - 4.4 Konfiguration af databaseforbindelse
5. Opsætning af React frontend
6. Implementering af brugerautentifikation
7. Implementering af email-verifikation
8. Fejlfinding
9. Afslutning

## 0. Anvendelse af applikation
Her beskrives anvendelsen af applikationen efter opsætning:

### 0.1 Anvendelse af pgAdmin interface
Hvis ikke du allerede har et PostgreSQL server image og et pgAdmin4 image køres disse kommandoer i powershell:
```
docker pull postgres
docker pull dpage/pgadmin4
```
For at starte containeren køres "docker-compose up -d" i powershell. Du skal være i den mappe, hvis din **docker-compose.yml** fil er.

**Bemærk:** Docker Desktop skal være kørende for, at containeren kan køre, ellers kan du ikke tilgå pgAdmin eller serveren.

Tilgå http://localhost:5050/ i din web browser for at komme ind på pgAdmin. Her indtastes de brugeroplysninger, som findes i din docker-compose fil:

![pgAdmin login](https://github.com/user-attachments/assets/c773237f-c3ec-4e90-9d7d-207408ce89fe)

For at forbinde serveren til pgAdmin gøres følgende:

1. Tryk på "Add New Server".
2. Inde i **General** tilføjer du ved "Name" det navn du vil give databasen inde i panelet.
3. Inde i **Connection** tilføjer du
    - Host name/address: my-postgres-db
    - Port: 5432
    - Maintenance database: postgres
    - Username: borgertinget
    - Password: borgertinget123
4. Tryk på "Save"

Tabellen "Users" findes ved Databases -> borgertinget -> Schemas -> public -> Tables

## 0.2 Kør og tilgå .NET- og React-applikation
Du skal have to terminaler åbne.

I den ene terminal skal du være i mappen "backend", og her kører du:

```
dotnet run
```

I den anden terminal skal du være i mappen "frontend", og her kører du:
```
npm run dev
```

**Bemærk:** Hvis du får en fejl omkring disabled scripts, skal du køre dette i terminalen først:

```
Set-ExecutionPolicy Unrestricted -Scope Process
```
Du kan nu tilgå hjemmesiden ved http://localhost:5173/ og swagger ved http://localhost:5218/swagger/

## 0.3 Login med testkonto
N/A

## 0.4 Opret egen konto
Når du er inde på loginsiden skal du:
1. Tryk på "her"
2. Indtast godkendte brugeroplysninger
    * Kodeord skal være mindst 8 tegn, mindst et stort tegn og mindst et tal
3. Tryk på "Opret konto" og vent på succes-besked
4. Gå ind på din e-mail, og find den sendte mail fra borgertinget
5. Tryk på verifikationslinket
6. Du kan nu logge ind

## 1. Introduktion
Denne dokumentation beskriver den samlede implementering af brugergodkendelse og e-mail-verifikation i vores .NET/React applikation. Løsningen inkluderer en Docker Compose-opsætning med PostgreSQL og pgAdmin.

## 2. Teknologier
* .NET 9+
* React 18+
* PostgreSQL 14
* pgAdmin 4
* Docker + Docker Compose
* MailKit + MimeKit

## 3. Opsætning af .NET backend
Et .NET projekt med version 9.0 er allerede oprettet. Inde i mappen med .csproj-filen tilføjes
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
Kort fortalt gør pakkerne følgende:
* BCrypt anvendes til hashing og validering af passwords.
* MailKit er en e-mail-klient, som bruges til at sende/modtage e-mails i appikationer.
* JwtBearer tilføjer JWT-tokens til applikationen (se afsnit 6 om brugerautentifikation).
* OpenApi tilføjer Swagger dokumentation (anvendt under udvikling).
* EntityFrameWorkCore(.*) anvendes til arbejde med database.
    * EntityFrameWorkCore.PostGreSQL muliggør integration mellem EF Core og PostgreSQL databaser.
* Swashbuckle.AspNetCore gør det muligt at teste API-endpoints gennem en interaktiv ui.

## 4. Opsætning af Docker Compose med PostgreSQL og pgAdmin
### 4.1 Hent images
Kør disse kommandoer i powershell for at hente images til PostgreSQL og pgAdmin:
```
docker pull postgres
docker pull dpage/pgadmin4
```

### 4.2 Oprettelse af docker-compose.yml
Der oprettes én docker container, som indeholder to images: selve PostgreSQL serveren og pgAdmin panelet:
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
### 4.3 Start af containeren
For at starte containeren køres "docker-compose up -d" i terminalen.

**Bemærk:** Docker Desktop skal være kørende for, at containeren kan køre, ellers kan du ikke tilgå pgAdmin eller serveren. Se afsnit 0.1 for dokumentation af forbindelse mellem PostgreSQL og pgAdmin.

### 4.4 Konfiguration af databaseforbindelse
I dit .NET projekt tilføjes følgende til filen "appsettings.json":
```
"ConnectionStrings": {
      "DefaultConnection": "Host=localhost;Port=5432;Database=borgertinget;Username=borgertinget;Password=borgertinget123"
    },
```
I Program.cs skal forbindelsen mellem PostgreSQL serveren og .NET oprettes under opstart:
```
using Microsoft.EntityFrameworkCore;
(...)
builder.Services.AddDbContext<DataContext>(options => options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));
(...)
```
## 5. Opsætning af React frontend
**Bemærk:** Hvis der under opsætning eller kørsel af dit React projekt kommer en fejl med "running scripts is disabled", så kør følgende kommando:
```
Set-ExecutionPolicy Unrestricted -Scope Process
```

I root mappen køres følgende kommando i terminalen:
```
npm create vite@latest frontend --template react
```

Følg nu opsætning i terminalen:
* Vælg React som framework
* Vælg TypeScript som variant

Inde i frontend mappen skal følgende skrives i terminalen:
```
npm install
npm install axios react-router-dom
npm run dev
```
Nu kan du tilgå hjemmesiden ved http://localhost:5173/

## 6. Implementering af brugerautentifikation
## 7. Implementering af email-verifikation
## 8. Fejlfinding
## 9. Afslutning