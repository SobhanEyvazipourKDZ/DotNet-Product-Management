# DotNet Product Management

A simple product management application built with C#, ASP.NET Core MVC, Entity Framework Core, and SQLite. It provides basic CRUD operations for managing products through a responsive web interface.

## Features

- Create, view, edit, and delete products
- Product details management
- Form validation (client-side and server-side)
- SQLite database integration
- Entity Framework Core with Code First migrations
- Responsive user interface

## Technologies

- C#
- ASP.NET Core 10 MVC
- Entity Framework Core 10
- SQLite
- Bootstrap 5.3
- jQuery
- jQuery Validation

## Project Structure

```text
├── Controllers/
│   └── ProductsController.cs
├── Data/
│   └── ApplicationDbContext.cs
├── Migrations/
├── Models/
│   └── Product.cs
├── Views/
│   ├── Products/
│   └── Shared/
├── Program.cs
├── appsettings.json
└── ProductManager.csproj
```

## Getting Started

### Prerequisites

- .NET 10 SDK
- Entity Framework Core CLI

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/SobhanEyvazipourKDZ/DotNet-Product-Management.git
   ```

2. Navigate to the project directory:

   ```bash
   cd DotNet-Product-Management
   ```

3. Restore dependencies:

   ```bash
   dotnet restore
   ```

4. Create a database migrations:

   ```bash
   dotnet ef migrations add "Migration_Name"
   ```

5. Apply database migrations:

   ```bash
   dotnet ef database update
   ```

6. Run the application:

   ```bash
   dotnet run
   ```

## Database

The application uses SQLite with Entity Framework Core.

**Product Entity:**

- Id
- Name
- Description
- Price
- Quantity
- CreatedAt

# License

This project is distributed under the MIT License.

## Author

**Sobhan Eyvazipour**

- GitHub: [@SobhanEyvazipourKDZ](https://github.com/SobhanEyvazipourKDZ)
