<h1 align="center">Salas Unisucre</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Language: Python" width="104">
  <img src="https://img.shields.io/badge/Backend-FastAPI-00796B?style=flat-square&amp;logo=fastapi&amp;logoColor=white" alt="Backend: FastAPI" width="101">
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169A1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="Database: PostgreSQL" width="122">
  <img src="https://img.shields.io/badge/Templates-Jinja2-9C2020?style=flat-square&amp;logo=jinja&amp;logoColor=white" alt="Templates: Jinja2" width="102">
  <img src="https://img.shields.io/badge/Deployment-Docker%20Compose-1767A6?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Deployment: Docker Compose" width="159">
</p>

<p align="center"><strong>University of Sucre</strong></p>

<p align="center">
  <a href="#demo-views">View the demos</a> ·
  <a href="#technology-stack-and-architecture">Architecture</a> ·
  <a href="#main-workflows">Workflows</a>
</p>

Salas Unisucre is a web application for academic room scheduling and reservations at the University of Sucre. It brings room availability, reservation requests, and semester schedules together in a shared calendar. This replaces manual coordination in Excel with a shared view of when rooms are free.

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

## Demo views

These English-language recreations illustrate three screens from Salas Unisucre using fictional rooms, activities, and dates.

### Room calendar

The agenda brings classes and reservations into one view and shows which reservations are pending or confirmed.

![Demo agenda for Room A with a class, a confirmed reservation, and a pending reservation](https://github.com/user-attachments/assets/dfd6174b-a7b7-49eb-a191-e6132a6461fd)

### Reservation conflict preview

The request summary identifies an existing reservation that overlaps with the requested time slot.

![Demo request summary showing a time conflict with an existing reservation](https://github.com/user-attachments/assets/c915417a-ac58-4df0-a93d-ef2f99efc97c)

### Semester schedule import preview

Before applying an import, the preview summarizes the weekly classes in the file, the sessions generated for the selected dates, and how many are new or already scheduled.

![Demo semester import preview showing 72 generated sessions, 64 new and 8 already scheduled](https://github.com/user-attachments/assets/27b763f5-c1f8-4ec8-beaa-c6d00d491430)

## Development overview

The project was designed for a university scheduling workflow where classes, monitoring sessions, and institutional activities share the same rooms. The central design question was how to make occupancy easy to check while giving each request a clear outcome.

| Area of development | What it brought to the project |
| --- | --- |
| Room availability | A calendar view that brings academic sessions and reservations together, with room service status and available software alongside it. |
| Reservations | Separate workflows for academic requests, institutional activities, and tutoring sessions, with a review outcome users can follow. |
| Semester planning | A weekly schedule that can be prepared as a draft or imported from a spreadsheet, with a preview of conflicts before publication. |
| Room and resource management | A catalog that connects rooms with their available software and records service changes that affect planning. |
| User handover | Role-specific guides with screenshots, practice exercises, and answers to common questions. |

## How the design handles changes

- **Preview before publishing.** A draft semester schedule gives the person planning it an opportunity to review overlaps before it appears on the shared calendar.
- **Check availability when plans change.** A room can become unavailable between an initial search and a later decision. The application checks availability again at key steps, such as approving a reservation or moving an existing one.
- **Keep the outcome visible.** A request may include several room or time slots. Its details let users check the outcome of each item independently.
- **Allow for room outages.** A maintenance period can affect classes and reservations. The scheduling workflow includes an impact review so those changes can be assessed before they are applied.

## Testing approach

Automated tests cover representative workflows such as submitting and reviewing requests, detecting scheduling conflicts, and previewing semester imports. Backend integration tests use an isolated PostgreSQL database. Frontend tests cover interactions such as room selection, draft editing, and confirmation. The project also tested database backup and restoration in an isolated environment.

## Example use case

A coordinator needs a computer room for an academic activity. They check the calendar and available software, select a suitable slot, and submit a request. Once the request is reviewed, they can check the result in the same system.

For semester planning, a coordinator can prepare a weekly schedule, preview its impact on room calendars, resolve conflicts, and publish the reviewed schedule.
