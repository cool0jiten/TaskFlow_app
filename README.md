# TaskFlow

TaskFlow is a task management application built with **Kotlin, Jetpack Compose, and MVVM** for Android, backed by a lightweight **Node.js and Express REST API**. It demonstrates a clean, modern Android architecture with reactive UI state and a simple backend for creating, viewing, filtering, and updating tasks.

## Features

- View a list of tasks from the backend API.
- Filter tasks by assignee and status.
- Open task details.
- Create new tasks.
- Toggle task completion status.
- Reactive UI built with Jetpack Compose and Kotlin Flow.
- Dependency injection with Hilt.
- REST API integration using Retrofit and OkHttp.

## Tech stack

### Android
- Kotlin
- Jetpack Compose and Material 3
- MVVM architecture
- Kotlin Coroutines and Flow
- Hilt for dependency injection
- Retrofit 2.11.0 and OkHttp
- Gson for JSON serialization
- Navigation Compose

### Backend
- Node.js
- Express
- REST API
- JSON-file-based task storage

## Repository structure

```text
TaskFlow_app/
├── Android/             # Android application
│   ├── app/
│   └── README.md
└── Backend/             # Node.js / Express API
    ├── src/
    │   ├── routes/
    │   └── data/
    └── README.md
```

## Architecture

The Android application follows MVVM:

```text
Compose UI
    |
ViewModel
    |
Repository
    |
Remote data source (Retrofit)
    |
Node.js / Express REST API
    |
JSON task data
```

The UI observes state exposed by ViewModels using Kotlin Flow. The repository is responsible for coordinating data access through the remote API.

## Getting started

### Prerequisites

- Android Studio
- JDK 11
- Android SDK (the project is configured with compile SDK 37 and target SDK 35)
- Node.js and npm
- Android emulator or a physical Android device

### 1. Clone the repository

```bash
git clone https://github.com/cool0jiten/TaskFlow_app.git
cd TaskFlow_app
```

### 2. Start the backend

Open a terminal:

```bash
cd Backend
npm install
npm start
```

The API runs on port **3000** by default. Check that it is running:

```bash
curl http://localhost:3000/health
```

### 3. Run the Android app

1. Open the `Android` directory in Android Studio.
2. Allow Gradle to sync and install any required SDK components.
3. Confirm that the backend is running.
4. Run the app on an emulator or a connected device.

#### API base URL

The Android app's Retrofit base URL is configured in:

`Android/app/src/main/java/com/taskflow/app/di/NetworkModule.kt`

The current emulator configuration uses:

```text
http://10.0.2.2:3000/
```

- **Android emulator:** `10.0.2.2` routes to the host machine's localhost.
- **Physical Android device:** replace the emulator host with your computer's local network IP address, and ensure the phone and computer can reach each other on the same network.
- Ensure port **3000** is accessible through your computer's firewall.

## API endpoints

The backend currently exposes these endpoints:

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Check API health |
| GET | `/api/tasks` | Retrieve tasks |
| POST | `/api/tasks` | Create a task |
| PATCH | `/api/tasks/:id/toggle` | Toggle task completion |

### Example: create a task

```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Prepare release",
    "description": "Complete testing and prepare the app release",
    "assignee": "Alex"
  }'
```

Use the backend route implementation and Android API models as the source of truth for required fields and response structure.

## Build and test

From Android Studio, use **Build > Make Project** to compile the Android application and run the available unit or instrumentation tests.

For the backend, use the scripts defined in `Backend/package.json`:

```bash
cd Backend
npm install
npm start
```

## Data storage and project scope

- The backend stores task data in a JSON file under `Backend/src/data/`; it does not currently use a database.
- This project is intended as a focused task-management sample and learning/reference implementation.
- Authentication and user accounts are not currently implemented. Do not expose the API publicly without adding appropriate security and access controls.

## Detailed documentation

- [Android application documentation](Android/README.md)
- [Backend documentation](Backend/README.md)

## Contributing

Contributions and suggestions are welcome. For significant changes, open an issue first to discuss the proposed update.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes with a clear message.
4. Open a pull request describing the changes.

## License

No license has been specified yet. Contact the repository owner before reusing or distributing this project.
