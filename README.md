```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddBackend(o => o.Use("C#", ".NET 10", "ASP.NET Core", "EF Core"))
    .AddDatabases(o => o.Use("MSSQL", "PostgreSQL", "Neo4j", "Redis", "SQLite"))
    .AddFrontend(o => o.Use("React", "TypeScript"))
    .AddMobile(o => o.Use("Flutter"))
    .AddDeployment(o => o.Use("Docker", "GitHub Actions", "a few servers of my own"));

var zsolt = builder.Build();

zsolt.UseCaffeine();
zsolt.UseRateLimiter();   // one side project at a time (allegedly)

zsolt.MapGet("/me", () => new
{
    Role = ".NET Backend Engineer",
    Location = "Hungary",
    CurrentlyBuilding = "traveltracker.hu"
});

zsolt.MapGet("/projects", () => new[]
{
    new { Url = "traveltracker.hu", What = "Trip tracking with maps, web client + Flutter app" },
    new { Url = "pevolley.hu",      What = "Volleyball tournament platform, 600+ visits during the event" }
});

zsolt.MapGet("/projects/graveyard", () => Results.StatusCode(418));   // I'm a teapot

zsolt.MapGet("/trophies", () => new[]
{
    new { Event = "Morgan Stanley Code to Give",   Year = 2022, Result = "Honorable Mention" },
    new { Event = "University Programming Contest", Year = 2023, Result = "3rd place" }
});

zsolt.MapGet("/learning", () => new[]
{
    "Building real workflows around AI coding agents: what to delegate, what to review, what to keep"
});

zsolt.MapGet("/uses", () => new[]
{
    "Visual Studio 2026", "VS Code", "SQL Server Management Studio", "Docker Desktop"
});

zsolt.MapGet("/debug", (Severity s) => s switch
{
    Severity.Low  => "coffee",
    Severity.High => "coffee && volleyball || gym",
    _             => "git blame, then quietly fix my own commit"
});

zsolt.MapGet("/offline", () => "Volleyball court or gym");

zsolt.MapGet("/healthz", () => Results.Ok("Uptime: still running on coffee"));

zsolt.MapGet("/repos", () => Results.Forbid());   // most of them are private, ask me about them

zsolt.MapPost("/hire", () => Results.Redirect("https://www.linkedin.com/in/zsolt05/"));

zsolt.Run();
```

[balizsolt.hu](https://balizsolt.hu) · [LinkedIn](https://www.linkedin.com/in/zsolt05/)
