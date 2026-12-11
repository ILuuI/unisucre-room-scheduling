# Salas Unisucre

Salas Unisucre is a web application for academic room scheduling and reservations at the University of Sucre. It brings room availability, reservation requests, and semester schedules together in a shared calendar.

**Developed and documented by Lucas Rivadeneira Zarza.**

## Project features

- Check room availability, service status, and available software.
- Request rooms for academic and institutional activities, then track the outcome.
- Coordinate rooms for academic tutoring sessions.
- Prepare semester schedules and review conflicts before publishing them.

## Technology stack and architecture

The web interface provides forms and calendars. The application processes requests and coordinates academic schedules. The database stores schedules, reservations, and the resource catalog.

```mermaid
flowchart LR
    Browser["Web interface<br/>Jinja2 · Bootstrap · JavaScript · FullCalendar"]
    Application["Application<br/>Python · FastAPI"]
    Data[("Data storage<br/>SQLAlchemy · PostgreSQL")]
    Browser <-->|"Queries and forms"| Application
    Application <-->|"Schedules and reservations"| Data
```

The project uses **Alembic** for database migrations, **Docker Compose** for deployment, and **pytest** for automated testing.

## Main workflows

### Room reservation

```mermaid
flowchart LR
    A["Check room availability"] --> B["Submit a reservation request"]
    B --> C["Review the request"]
    C --> D["Check the outcome"]
```

### Academic scheduling

```mermaid
flowchart LR
    A["Prepare the weekly schedule"] --> B["Preview the import"]
    B --> C["Review conflicts"]
    C --> D["Publish the schedule"]
    D --> E["View the calendar"]
```
