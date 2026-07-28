# EventGenie

EventGenie is a graduation project that helps users discover nearby events, receive preference-based recommendations, create multi-event trip plans, and socialize in event-specific chat rooms.

> **Repository scope:** This repository contains the **ASP.NET Core backend API**. The Android/Kotlin client shown in the screenshots is not present in the available project archive.

## Highlights

- Personalized event recommendations based on user preferences
- Nearby event discovery using location data
- Ticketmaster Discovery API integration
- AI-generated event selections and short trip comments
- Multi-event trip creation, active route management, and route history
- Event-specific group chat rooms
- User, location, event, and trip management endpoints
- Swagger/OpenAPI interface for API exploration

## Screenshots

<p align="center">
  <img src="docs/screenshots/home.png" width="240" alt="EventGenie home screen">
  <img src="docs/screenshots/foryou.png" width="240" alt="Personalized event recommendations">
  <img src="docs/screenshots/tripplan.png" width="240" alt="Create trip plan screen">
</p>

<p align="center">
  <img src="docs/screenshots/mytrip.png" width="240" alt="Upcoming trip events">
  <img src="docs/screenshots/routemap.png" width="240" alt="Trip route map">
  <img src="docs/screenshots/alerts.png" width="240" alt="Route history screen">
</p>

<p align="center">
  <img src="docs/screenshots/history.png" width="240" alt="Event chat rooms">
  <img src="docs/screenshots/chats.png" width="240" alt="Event group chat">
  <img src="docs/screenshots/livechat.png" width="240" alt="External ticket purchase flow">
</p>

## Tech Stack

- **Backend:** ASP.NET Core Web API, C#, .NET 8
- **Data access:** Entity Framework Core 9
- **Database:** MySQL with Pomelo Entity Framework Core provider
- **External services:** Ticketmaster Discovery API, OpenAI API
- **API documentation:** Swagger / OpenAPI
- **Mobile client shown above:** Android / Kotlin *(source code not included in this repository)*

## Project Structure

```text
EventGenie/
├── Controllers/     # HTTP API endpoints
├── Data/            # EF Core database context
├── Helpers/         # Geographic and neighboring-city helpers
├── Interfaces/      # Repository contracts
├── Migrations/      # EF Core migrations
├── Models/          # Domain models and request DTOs
├── Repositorys/     # Data-access implementations
├── Response/        # API response models
├── Services/        # Ticketmaster, OpenAI, and location services
└── Program.cs       # Application setup and dependency injection
```

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- MySQL 8+
- Ticketmaster Discovery API key
- OpenAI API key

### Configuration

Do not commit real credentials. Configure secrets with [.NET user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) or environment variables.

From the `EventGenie` project directory:

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Port=3306;Database=eventgenie;User=YOUR_USER;Password=YOUR_PASSWORD;"
dotnet user-secrets set "TicketmasterAPI:ApiKey" "YOUR_TICKETMASTER_KEY"
dotnet user-secrets set "OpenAI:ApiKey" "YOUR_OPENAI_KEY"
dotnet user-secrets set "Jwt:Key" "YOUR_LONG_RANDOM_SECRET"
```

Alternatively, use environment variables such as `ConnectionStrings__DefaultConnection`, `TicketmasterAPI__ApiKey`, and `OpenAI__ApiKey`.

### Database and Run

```bash
dotnet tool restore
dotnet ef database update
dotnet run
```

The API listens on `http://localhost:5118`. In the Development environment, Swagger UI is available at `http://localhost:5118/swagger`.

## Main API Areas

| Area | Base route | Purpose |
|---|---|---|
| Users | `/api/User` | Registration-style user creation, login, profile and preference management |
| Locations | `/api/Location` | Manual or detected user location management |
| Events | `/api/Event` | Nearby discovery and personalized recommendations |
| Ticketmaster | `/api/Ticketmaster` | Date-range event retrieval |
| Trips | `/api/Trip` | Create, update, archive, list, and delete trip routes |
| Chat | `/api/Chat` | Event-room messages and room management |
| AI recommendations | `/api/Chatgpt` | AI-assisted event selection and comments |

## Security Note

The supplied academic-project archive contained credentials in `appsettings.json`; they have been replaced with placeholders for this public repository. Any previously used database password or API key should be revoked and rotated before deployment. The current codebase should also receive a production security review—especially authentication, password hashing, authorization, CORS, input validation, and secret management—before being exposed publicly.

## Status

Academic graduation-project backend. The API source is available; the original Kotlin client source could not be found in the provided workspace or archive.

## Author

**Sena Akyüz**

