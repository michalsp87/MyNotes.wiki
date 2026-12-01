# Architektura MyNotes

Diagram kontenerów (C4, poziom 2).

```mermaid
flowchart TB
    user([Użytkownik])

    subgraph clients[Klienci]
        web[Frontend React<br/><small>Azure Static Web Apps</small>]
        android[Aplikacja Android<br/><small>offline, lokalne notatki</small>]
    end

    subgraph azure[Azure]
        api[.NET API<br/><small>REST, synchronizacja</small>]
        db[(Azure SQL<br/><small>notatki, embeddingi</small>)]
        ollama[Ollama<br/><small>kontener, model AI</small>]
    end

    github[GitHub<br/><small>CI/CD + GHCR</small>]

    user --> web
    user --> android
    web -->|HTTPS/JSON| api
    android -->|HTTPS/JSON, sync| api
    api --> db
    api -->|podsumowania, embeddingi| ollama
    github -.->|build i deploy obrazu| api
```

## Elementy

| Element | Technologia | Odpowiedzialność |
|---|---|---|
| Frontend React | React, Azure Static Web Apps | UI w przeglądarce |
| Aplikacja Android | Kotlin, lokalny plik | Notatki offline + synchronizacja |
| .NET API | ASP.NET Core | Logika, synchronizacja, dostęp do danych i AI |
| Azure SQL | Azure SQL Database | Notatki i embeddingi (trwała resource group) |
| Ollama | Kontener Docker | Lokalny model AI, przełączalny na zewnętrznego dostawcę |
| GitHub | Actions + GHCR | CI/CD, obrazy kontenerów |