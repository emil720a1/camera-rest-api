# Camera REST API

Spring Boot REST API for retrieving camera information and capturing a camera snapshot through an external DummyJSON service.

## Features

- Retrieves camera information from an external API through Spring Cloud OpenFeign.
- Captures a snapshot from an external API.
- Returns camera information as JSON.
- Decodes the snapshot Base64 payload and returns the image as a JPEG.
- Provides API documentation through Swagger UI.
- Includes service-layer logging with Lombok and SLF4J.

## Technology Stack

- Java 21
- Spring Boot 3.3.5
- Maven
- Spring Web
- Spring Cloud OpenFeign
- Springdoc OpenAPI
- Lombok

## Architecture

The application follows a layered architecture:

```text
HTTP client
    |
Controller
    |
Service
    |
OpenFeign client
    |
External DummyJSON API
```

Package responsibilities:

- `controller` — exposes REST endpoints and builds HTTP responses.
- `service` — contains application logic and logging.
- `client` — defines external HTTP requests with OpenFeign.
- `dto` — describes external and API response data.

## External API

The application uses the following DummyJSON endpoints:

| Purpose | Method | URL |
|---|---|---|
| Camera information | GET | `https://dummyjson.com/c/0716-c5cb-4391-afc3` |
| Camera snapshot | PUT | `https://dummyjson.com/c/382a-be11-44ef-8b0c` |

## Local API

### Get camera information

```http
GET /api/v1/camera/info
```

Example response:

```json
{
  "id": 123,
  "device_type": "camera",
  "status": "online",
  "features": [
    "motion_detection",
    "night_vision",
    "audio"
  ],
  "location": {
    "room": "office",
    "floor": 2
  }
}
```

### Capture a snapshot

```http
POST /api/v1/camera/snapshot
```

The endpoint calls the external PUT endpoint, decodes the returned Base64 image, and responds with:

```http
Content-Type: image/jpeg
```

No request body is required.

## Requirements

- JDK 21
- Internet access for downloading Maven dependencies and calling DummyJSON

Verify the active Java version before running the application:

```bash
java -version
```

## Running the Application

Run the tests:

```bash
./mvnw test
```

Start the application:

```bash
./mvnw spring-boot:run
```

The application starts on:

```text
http://localhost:8080
```

## Swagger UI

Open the interactive API documentation at:

```text
http://localhost:8080/swagger-ui/index.html
```

The OpenAPI document is available at:

```text
http://localhost:8080/v3/api-docs
```

## Command-Line Examples

Request camera information:

```bash
curl http://localhost:8080/api/v1/camera/info
```

Request a JPEG snapshot and save it to a file:

```bash
curl -X POST \
  http://localhost:8080/api/v1/camera/snapshot \
  -o camera-snapshot.jpg
```

## Project Structure

```text
src/
├── main/
│   ├── java/com/example/demo/
│   │   ├── client/
│   │   │   └── CameraClient.java
│   │   ├── controller/
│   │   │   └── CameraController.java
│   │   ├── dto/
│   │   │   ├── CameraInfoDto.java
│   │   │   └── SnapshotDto.java
│   │   ├── service/
│   │   │   └── CameraService.java
│   │   └── CameraRestApiApplication.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/example/demo/
        └── CameraRestApiApplicationTests.java
```

## Design Notes

- OpenFeign handles communication with the external service.
- Jackson maps external JSON responses to Java records.
- Constructor injection is used for service and controller dependencies.
- Snapshot Base64 decoding is performed at the HTTP boundary before returning the JPEG response.
- The external snapshot operation uses `PUT`, while the local user-facing endpoint uses `POST` as required by the application contract.
