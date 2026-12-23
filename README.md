# SmartTracker

A native Android application for tracking habits, logging workouts, and monitoring personal progress.

**Academic project | May 2026 | Two-person team**

## Overview

SmartTracker brings daily routines and workout sessions together in one mobile application. Users can create habits, track activity completion and view daily and weekly progress.

The project was developed collaboratively with a focus on integrating a native Android interface with a server-side API and relational database.

## Features

- User registration and login
- Categorized daily and weekly habits with streak tracking
- Workout logging, including duration, intensity, and completion status
- Daily task tracking and completion controls
- Progress dashboard with daily summaries and weekly breakdowns
- Persistent session state and app preferences

## Screenshots

<table>
  <tr>
    <td align="center"><b>Login</b></td>
    <td align="center"><b>Home</b></td>
    <td align="center"><b>Habits</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/screen-01.webp" width="235" alt="SmartTracker login screen"></td>
    <td><img src="screenshots/screen-02.webp" width="235" alt="Home screen with add activity dialog"></td>
    <td><img src="screenshots/screen-03.webp" width="235" alt="Categorized habit list"></td>
  </tr>
  <tr>
    <td align="center"><b>Workouts</b></td>
    <td align="center"><b>Progress</b></td>
    <td></td>
  </tr>
  <tr>
    <td><img src="screenshots/screen-04.webp" width="235" alt="Workout completion tracking"></td>
    <td><img src="screenshots/screen-05.webp" width="235" alt="Daily and weekly progress dashboard"></td>
    <td></td>
  </tr>
</table>

## Technical Stack

| Layer | Technologies |
|---|---|
| Android client | Java, XML, Android SDK, Android Studio |
| UI components | Material Components, RecyclerView, ConstraintLayout |
| Networking | Volley, REST API, JSON |
| Server | PHP, mysqli |
| Database | MySQL |
| Session and preferences | SharedPreferences |
| Local development | XAMPP, Apache |

## Architecture

SmartTracker uses a three-tier client-server architecture.

```mermaid
flowchart TD
    A["Android application<br/>Java + XML"] <-->|"HTTP requests / JSON responses"| B["PHP REST API"]
    B <-->|"Prepared SQL statements"| C[("MySQL database")]
    A --- D["SharedPreferences<br/>Session and app settings"]
```

The Android application sends asynchronous requests to PHP endpoints using Volley. The server processes those requests and interacts with MySQL, then returns results to the client. The Android interface refreshes the relevant lists and progress indicators after successful updates.

## My Role and Contributions

**Backend Developer & Frontend Contributor**

This was a collaborative two-person project. My primary focus was the backend and application logic, while I also assisted my teammate with the Android user interface when needed.

- Developed application logic in Java.
- Contributed to user registration, login, and session handling.
- Worked on habit and workout tracking functionality and completion logic.
- Contributed to integration between the Android client, REST API, and persistent data storage.
- Assisted with progress calculations and XML interface integration.
- Collaborated on debugging and testing the application.

## Development Experience

One of the main challenges was integrating the user interface, application logic, networking, and persistent storage into a consistent user experience. Working in a small team also required coordinating responsibilities and troubleshooting integration issues together.

The project strengthened my understanding of mobile application development, client-server architecture, database-backed systems, and collaborative development.

## Technical Documentation

[View the SmartTracker Architecture Presentation](docs/SmartTracker-Architecture.pdf)

## Project Status and Source Code

SmartTracker is a functional academic prototype developed in a local environment. Production deployment would require additional security hardening, including authentication and transport protection.

This repository serves as a public showcase. The original application source code is not included.
