# AI Traffic Management Backend

Spring Boot REST backend for traffic density monitoring and signal control.

## Run

```powershell
cd backend
mvn spring-boot:run
```

The API starts on `http://localhost:8080`.

## Endpoints

- `GET /api/traffic/status`
- `GET /api/traffic/roads`
- `GET /api/traffic/vehicle-count`
- `GET /api/traffic/health`
- `GET /api/video/frame`

The service runs in simulated mode when OpenCV or a camera is unavailable.
