# AI Traffic Management System

A Java and Spring Boot prototype for monitoring traffic at a four-road junction. The backend exposes a REST API, while a lightweight HTML, CSS, and JavaScript frontend displays traffic status and (when available) a camera feed.

> **Scope:** This project is intended for educational and demonstration use. It is not a certified traffic-control system and must not be used to control public-road signals.

## Features

- REST endpoints for traffic status, road details, vehicle counts, and service health
- Traffic-density classification and configurable green-signal timing
- Four-road junction prioritization
- Optional OpenCV-based camera capture and vehicle detection
- Simulated status data when OpenCV or a usable camera is unavailable
- Browser-based dashboard with periodic status updates

## Project layout

```text
Ai traffic mangement system/
├── backend/                 # Standalone copy of the Maven backend
├── frontend/
│   ├── css/
│   ├── js/
│   └── index.html
├── src/main/java/           # Backend sources for the root Maven project
├── src/main/resources/
├── pom.xml
└── setup-opencv.ps1
```

The project currently contains a root Maven project and a standalone copy under `backend/`. The commands below use the root project. To use the standalone copy instead, run them from the `backend` directory.

## Requirements

- JDK 11 or later
- Apache Maven 3.6 or later
- A modern browser
- Optional: OpenCV Java bindings and a camera for live video and detection

OpenCV is optional. Without it, the API can run in simulated mode; live camera features will be unavailable. See [OPENCV_SETUP.md](OPENCV_SETUP.md) for setup details.

## Run locally

From the repository root, enter the project directory:

```powershell
cd "Ai traffic mangement system"
```

Start the backend:

```powershell
mvn spring-boot:run
```

The API listens at `http://localhost:8080`. Verify it is running:

```text
http://localhost:8080/api/traffic/health
```

In another terminal, serve the frontend:

```powershell
cd "Ai traffic mangement system\frontend"
python -m http.server 3000
```

Open `http://localhost:3000` in a browser. The frontend is configured to call the backend at `http://localhost:8080/api`.

To package the application instead of running it directly:

```powershell
mvn clean package
```

### Optional OpenCV setup

For camera-based detection, install OpenCV 4.8 Java bindings and configure the JAR and native libraries as described in [OPENCV_SETUP.md](OPENCV_SETUP.md). The provided [setup script](setup-opencv.ps1) assists with configuring a local installation. A camera accessible as device index `0` is expected by default.

## API reference

Base URL: `http://localhost:8080/api`

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/traffic/health` | Service health and initialization mode |
| `GET` | `/traffic/status` | Current junction status, road counts, densities, and signal timing |
| `GET` | `/traffic/roads` | Details for the four roads |
| `GET` | `/traffic/vehicle-count` | Current camera vehicle count and initialization state |
| `GET` | `/video/frame` | Current camera frame as a Base64-encoded JPEG |

Example status response:

```json
{
  "roadVehicleCounts": [5, 12, 8, 20],
  "densities": ["LOW", "MEDIUM", "MEDIUM", "HIGH"],
  "currentGreenRoad": 3,
  "remainingTime": 25,
  "emergencyActive": false,
  "statusMessage": "System Running"
}
```

`currentGreenRoad` is a zero-based index (`0` through `3`). The video endpoint requires OpenCV and a functioning camera; it returns an error response when the camera is unavailable.

## Traffic logic

Traffic density is derived from the vehicle count:

| Vehicle count | Density |
| --- | --- |
| `0–5` | `LOW` |
| `6–15` | `MEDIUM` |
| `16–25` | `HIGH` |
| `26+` | `EMERGENCY` |

Base green durations are 10 seconds for low, 20 seconds for medium, and 30 seconds for high traffic. Emergency density adds a 20-second extension. The implementation uses one camera feed and simulated variations to represent the other roads; it does not provide four independent road measurements.

## Configuration and development

- Backend port: `src/main/resources/application.properties` (`server.port`)
- Frontend API base URL: `frontend/js/api.js`
- Backend entry point: `src/main/java/com/traffic/management/TrafficManagementApplication.java`
- Traffic API controller: `src/main/java/com/traffic/management/controller/TrafficController.java`
- Video API controller: `src/main/java/com/traffic/management/controller/VideoStreamController.java`
- Traffic service: `src/main/java/com/traffic/management/service/TrafficManagementService.java`

Additional setup guidance is available in [QUICK_START.md](QUICK_START.md) and [BUILD_FIX.md](BUILD_FIX.md).
