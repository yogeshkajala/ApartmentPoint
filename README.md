# ApartmentPoint

Manages Apartment Concerns like monthly maintenance and expenses.

A full-stack application with an Angular 18 frontend and .NET Core 8 backend API.

## Project Structure

```
.
├── backend/
│   └── DataApp.Api/          # .NET 8 Web API
├── frontend/
│   └── data-app/             # Angular 18 SPA
├── .github/workflows/
│   └── ci.yml                # GitHub Actions CI pipeline
└── DataApp.sln               # .NET solution file
```

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js 20+](https://nodejs.org/)
- [Angular CLI 18](https://angular.dev/) (`npm install -g @angular/cli@18`)

## Getting Started

### Backend

```bash
cd backend/DataApp.Api
dotnet restore
dotnet run
```

The API starts at `http://localhost:5000` by default.

### Frontend

```bash
cd frontend/data-app
npm install
ng serve
```

The app starts at `http://localhost:4200` by default.

## CI Pipeline

GitHub Actions runs on every push and PR to `main`:

- **Backend**: restore, build, test
- **Frontend**: install, build

## Development

- Backend API project uses minimal APIs (Program.cs)
- Frontend uses standalone components with routing and SCSS styling
