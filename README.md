<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=210&section=header&text=ESP32%20Pin%20Control&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Flutter%20Clean%20Architecture%20Client%20for%20ESP32%20Wi-Fi%20GPIO%20Control%20%26%20Monitoring&descSize=16&descAlignY=58" width="100%" alt="ESP32 Pin Control Banner" />

<br />

[![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A)](https://docs.flutter.dev/)
[![Dart SDK](https://img.shields.io/badge/Dart-%5E3.7.2-396685?style=for-the-badge&logo=dart&logoColor=79ADAD&labelColor=21384A)](https://dart.dev/)
[![State Management](https://img.shields.io/badge/flutter__bloc-Cubit-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A)](https://pub.dev/packages/flutter_bloc)
[![ESP32](https://img.shields.io/badge/ESP32-Wi--Fi%20HTTP-396685?style=for-the-badge&logo=espressif&logoColor=79ADAD&labelColor=21384A)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)
[![Version](https://img.shields.io/badge/Version-1.0.0%2B1-396685?style=for-the-badge&labelColor=21384A)](pubspec.yaml)

<p>
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#hardware-and-esp32-setup">Hardware &amp; Setup</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#project-structure">Project Structure</a>
</p>

</div>

---

## Overview

**ESP32 Pin Control** (`esp32_app`, Android launcher label: **AIET ESP32**) is a Flutter application structured with **Clean Architecture** and **Cubit (`flutter_bloc`)** for bidirectional GPIO control and monitoring of an ESP32 microcontroller over a local Wi-Fi network.

The client communicates directly with an ESP32 HTTP web server using plain-text binary state strings:

- **Output Control (`POST /update`)** — Sends a 13-character binary string (`'0'` / `'1'`) to toggle 13 output GPIO pins.
- **Input Monitoring (`GET /getStates`)** — Polls a 5-character binary string (`'0'` / `'1'`) every 2 seconds to reflect live sensor or switch states on 5 input GPIO pins.

### Runtime Defaults (Defined in Code)

| Parameter | Default Value | Source |
| :--- | :--- | :--- |
| **ESP32 IP Address** | `192.168.1.100` | [`lib/core/constants/app_strings.dart`](lib/core/constants/app_strings.dart) |
| **Output Pins** | `13` (`Pin 1` – `Pin 13`) | [`lib/core/injection/injection_container.dart`](lib/core/injection/injection_container.dart) |
| **Input Pins** | `5` (`Input Pin 1` – `Input Pin 5`) | [`lib/core/injection/injection_container.dart`](lib/core/injection/injection_container.dart) |
| **Update Endpoint** | `POST /update` (`text/plain`) | [`lib/data/datasources/esp32_data_source.dart`](lib/data/datasources/esp32_data_source.dart) |
| **Input Read Endpoint** | `GET /getStates` (`text/plain`) | [`lib/data/datasources/esp32_data_source.dart`](lib/data/datasources/esp32_data_source.dart) |
| **Toggle Send Debounce** | `500 ms` | [`lib/presentation/bloc/pin_controller.dart`](lib/presentation/bloc/pin_controller.dart) |
| **Input Polling Interval** | `2 seconds` | [`lib/presentation/bloc/pin_controller.dart`](lib/presentation/bloc/pin_controller.dart) |
| **HTTP Request Timeout** | `5 seconds` | [`lib/data/datasources/esp32_data_source.dart`](lib/data/datasources/esp32_data_source.dart) |
| **Status Reset Delay** | `5 seconds` | [`lib/presentation/bloc/pin_controller.dart`](lib/presentation/bloc/pin_controller.dart) |

---

## Features

All features listed below correspond directly to the current implementation in `lib/` and platform configs:

- **13 Output Pin Toggles** — Dedicated [`PinToggleCard`](lib/presentation/widgets/pin_toggle_card.dart) cards with Material `Switch` controls for `Pin 1` through `Pin 13`.
- **Debounced Auto-Transmit & Manual Send** — Toggling any output switch schedules a `500 ms` debounced transmit (`PinCubit._debounceAndSend`) to avoid flooding the ESP32. Users can also trigger an immediate send via the **Send Pin States** button, which disables itself and shows a progress spinner while transmitting.
- **Periodic Input Pin Monitoring** — Polls `GET /getStates` every `2 seconds` via `Timer.periodic` and renders each of the 5 input pins in an [`InputPinIndicator`](lib/presentation/widgets/input_pin_indicator.dart) card with a green/grey LED indicator and `HIGH (1)` / `LOW (0)` status text. Background polling errors fail silently to avoid interrupting user feedback.
- **Runtime IP Address Configuration** — Editable **ESP32 IP Address** input field pre-populated with `192.168.1.100`. Updating the address updates `PinCubit` state immediately and restarts input polling against the new host.
- **Live Status & Error Banner** — Color-coded status feedback displays sending progress, timestamped success confirmations (`HH:MM:SS`), or error messages, then automatically returns `PinControlStatus` to `idle` after `5 seconds`.
- **Responsive Phone & Tablet Layout** — [`PinControlScreen`](lib/presentation/screens/pin_control_screen.dart) adapts padding, spacing, card aspect ratios, and grid column counts using screen orientation and a tablet breakpoint (`shortestSide >= 600`):
  - **Output Pin Grid**: `2` columns (phone portrait), `3` columns (phone landscape / tablet portrait), `4` columns (tablet landscape).
  - **Input Pin Grid**: `1` column (phone portrait), `2` columns (phone landscape), `3` columns (tablet portrait), `5` columns (tablet landscape).
- **Android Local HTTP & Initialization Error Handling** — Grants `android.permission.INTERNET` and enables cleartext LAN HTTP via [`network_security_config.xml`](android/app/src/main/res/xml/network_security_config.xml). Application bootstrap is wrapped in `runZonedGuarded` in [`lib/main.dart`](lib/main.dart) for centralized startup error logging.

---

## Tech Stack

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-UI%20Framework-396685?style=flat-square&logo=flutter&logoColor=79ADAD&labelColor=21384A)
![Dart](https://img.shields.io/badge/Dart-%5E3.7.2-396685?style=flat-square&logo=dart&logoColor=79ADAD&labelColor=21384A)
![BLoC](https://img.shields.io/badge/flutter__bloc-%5E8.1.4-396685?style=flat-square&logoColor=79ADAD&labelColor=21384A)
![GetIt](https://img.shields.io/badge/get__it-%5E7.6.7-396685?style=flat-square&logoColor=79ADAD&labelColor=21384A)
![HTTP](https://img.shields.io/badge/http-%5E1.3.0-396685?style=flat-square&logoColor=79ADAD&labelColor=21384A)
![Arduino](https://img.shields.io/badge/ESP32-Arduino%20WebServer-396685?style=flat-square&logo=arduino&logoColor=79ADAD&labelColor=21384A)

</div>

| Category | Package / Tool | Version / Spec | Role in Repository |
| :--- | :--- | :--- | :--- |
| **SDK** | Flutter & Dart | Dart `^3.7.2` | Cross-platform UI application framework |
| **State Management** | `flutter_bloc` | `^8.1.4` | `PinCubit`, `BlocProvider`, and `BlocBuilder` state flow |
| **Value Equality** | `equatable` | `^2.0.5` | Value equality on `PinCubitState` |
| **Dependency Injection** | `get_it` | `^7.6.7` | Service locator wiring in `injection_container.dart` |
| **Networking** | `http` | `^1.3.0` | HTTP `POST /update` and `GET /getStates` calls with 5s timeout |
| **UI & Icons** | Material Design, `cupertino_icons` | `^1.0.8` | Material widgets (`uses-material-design: true`) and Cupertino icons |
| **Additional Dependencies** | `provider`, `dartz` | `^6.1.2`, `^0.10.1` | Declared in [`pubspec.yaml`](pubspec.yaml) |
| **Testing & Linting** | `flutter_test`, `flutter_lints`, `mockito`, `build_runner` | `^5.0.0`, `^5.4.4`, `^2.4.8` | Lint rules (`analysis_options.yaml`), unit test harness & mock generation |
| **Firmware Reference** | Arduino C++ (`WiFi.h`, `WebServer.h`) | ESP32 Port `80` | Documented HTTP server sketch for ESP32 boards |
| **Android Build** | Kotlin Gradle DSL, Java 11 | `build.gradle.kts` | Android target (`com.example.esp32_app`, label `AIET ESP32`) |

> **Platform Scaffolds:** The repository contains Flutter platform folders for `android`, `ios`, `web`, `linux`, `macos`, and `windows`. Explicit cleartext HTTP configuration is currently present for Android (`network_security_config.xml`).

---

## Architecture

The Flutter app follows **Clean Architecture** with unidirectional dependency flow into the domain layer, wired through `GetIt` in [`lib/core/injection/injection_container.dart`](lib/core/injection/injection_container.dart).

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#21384A', 'primaryTextColor': '#FFFFFF', 'primaryBorderColor': '#79ADAD', 'lineColor': '#79ADAD', 'secondaryColor': '#396685', 'tertiaryColor': '#162430'}}}%%
flowchart TB
    subgraph Presentation["Presentation Layer (lib/presentation)"]
        UI["PinControlScreen<br/>PinToggleCard / InputPinIndicator"]
        Cubit["PinCubit & PinCubitState<br/>(500ms debounce • 2s polling)"]
        UI <--> Cubit
    end

    subgraph Domain["Domain Layer (lib/domain)"]
        SendUC["SendPinStatesUseCase"]
        GetUC["GetInputPinStatesUseCase"]
        RepoIface["ESP32Repository (abstract)"]
        Entity["PinState Entity"]
        SendUC --> RepoIface
        GetUC --> RepoIface
        RepoIface -. uses .-> Entity
    end

    subgraph Data["Data Layer (lib/data)"]
        RepoImpl["ESP32RepositoryImpl<br/>(PinState List ↔ '0'/'1' String)"]
        DS["ESP32DataSourceImpl<br/>(http.Client • 5s timeout)"]
        RepoImpl --> DS
    end

    subgraph Hardware["ESP32 Microcontroller (Wi-Fi LAN)"]
        ESP["WebServer :80<br/>POST /update • GET /getStates"]
    end

    Cubit --> SendUC
    Cubit --> GetUC
    RepoImpl -. implements .-> RepoIface
    DS -- "HTTP POST /update (13 chars)" --> ESP
    ESP -- "HTTP GET /getStates (5 chars)" --> DS

    style Presentation fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
    style Domain fill:#1A2C3B,stroke:#396685,stroke-width:1.5px,color:#FFFFFF
    style Data fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
    style Hardware fill:#396685,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
```

### Layer Responsibilities

| Layer | Directory | Key Types | Responsibility |
| :--- | :--- | :--- | :--- |
| **Core** | `lib/core/` | `sl` (`GetIt`), `AppStrings`, `Failure` | Dependency injection registration, app strings/defaults, failure types |
| **Domain** | `lib/domain/` | `PinState`, `ESP32Repository`, `SendPinStatesUseCase`, `GetInputPinStatesUseCase` | Core pin entity, repository contract, and use cases |
| **Data** | `lib/data/` | `ESP32RepositoryImpl`, `ESP32DataSource`, `ESP32DataSourceImpl` | Serializes `List<PinState>` to `'0'`/`'1'` strings and executes HTTP calls |
| **Presentation** | `lib/presentation/` | `PinCubit`, `PinCubitState`, `PinControlScreen`, `PinToggleCard`, `InputPinIndicator` | Reactive state management, debounce/polling timers, and responsive UI |

### Communication Flow

1. **Output Write Path**: User toggles a `PinToggleCard` → `PinCubit.togglePin()` updates state and starts a `500 ms` debounce timer → `SendPinStatesUseCase` → `ESP32RepositoryImpl` converts 13 `PinState` items to a `'0'`/`'1'` string → `ESP32DataSourceImpl` sends `HTTP POST http://<ip>/update` with `Content-Type: text/plain`.
2. **Input Polling Loop**: On startup (and whenever the IP changes), `PinCubit.startInputPolling()` calls `fetchInputPinStates()` every `2 seconds` → `GetInputPinStatesUseCase` → `ESP32DataSourceImpl` sends `HTTP GET http://<ip>/getStates` → `ESP32RepositoryImpl` parses each character (`'1'` = `true`, `'0'` = `false`) into 1-indexed `PinState` objects → `InputPinIndicator` cards update.

---

## Hardware and ESP32 Setup

### HTTP Communication Protocol

The Flutter client expects the ESP32 web server on **port 80** to expose the following endpoints:

| Method | Endpoint | Content-Type | Payload / Response | Description |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/` | `text/html` | HTML status page | Optional diagnostic root page |
| `POST` | `/update` | `text/plain` | Request body: **13 chars** of `'0'` / `'1'` (e.g. `1010011000010`) | Sets output GPIO pins (`'0'` = `LOW`, `'1'` = `HIGH`); returns `200` on success or `400` on invalid format/length |
| `GET` | `/getStates` | `text/plain` | Response body: **5 chars** of `'0'` / `'1'` (e.g. `10110`) | Reads 5 input GPIO pins (`'0'` = `LOW`, `'1'` = `HIGH`); returns `200` with state string |

### Documented GPIO Pin Mapping

The reference ESP32 sketch uses the following default pin assignments (confirm pin safety for your specific ESP32 board before wiring):

#### Output Pins (`outputPins[]` — 13 channels, initialized `OUTPUT` / `LOW`)

| App Label | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 | Pin 6 | Pin 7 | Pin 8 | Pin 9 | Pin 10 | Pin 11 | Pin 12 | Pin 13 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ESP32 GPIO** | `2` | `4` | `5` | `12` | `13` | `14` | `15` | `16` | `17` | `18` | `19` | `21` | `22` |

#### Input Pins (`inputPins[]` — 5 channels, initialized `INPUT_PULLUP`)

| App Label | Input Pin 1 | Input Pin 2 | Input Pin 3 | Input Pin 4 | Input Pin 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **ESP32 GPIO** | `34` | `35` | `36` | `39` | `23` |
| **Notes** | Input-only GPIO | Input-only GPIO | Input-only GPIO | Input-only GPIO | General-purpose GPIO |

> [!NOTE]
> **Hardware Wiring:**
> - Ensure appropriate external circuits (pull-up/pull-down resistors) for your input pins as needed. On standard ESP32 boards, GPIOs `34`–`39` are input-only and lack internal pull-up resistors in hardware, so external resistors are recommended for passive switches.
> - The reference sketch configures `pinMode(inputPins[i], INPUT_PULLUP)` by default for switches wired to `GND`; switch to `INPUT` mode if using external resistors or sensors that actively drive the pin `HIGH`/`LOW`.

### Reference ESP32 Arduino Sketch

<details>
<summary><strong>Click to expand the documented ESP32 Arduino firmware sketch (WiFi.h + WebServer.h)</strong></summary>

Upload the following sketch to your ESP32 using the Arduino IDE, replacing `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` with your own network credentials:

```cpp
#include <WiFi.h>
#include <WebServer.h> // Use the standard WebServer library

// --- Wi-Fi Credentials ---
const char* ssid = "YOUR_WIFI_SSID";       // Replace with your Wi-Fi network name
const char* password = "YOUR_WIFI_PASSWORD"; // Replace with your Wi-Fi password

// --- Web Server Setup ---
WebServer server(80); // Create a web server object on port 80

// --- GPIO Pins for Output Control ---
// Make sure these pins are safe to use as outputs on your specific ESP32 board
const int outputPins[] = {2, 4, 5, 12, 13, 14, 15, 16, 17, 18, 19, 21, 22}; // Example GPIOs for output
const int numOutputPins = sizeof(outputPins) / sizeof(outputPins[0]); // Should match Flutter app (13)

// --- GPIO Pins for Input Reading ---
// Choose 5 pins suitable for input. Pins 34-39 are input-only and good choices.
// Other pins like 23, 25, 26, 27, 32, 33 are also often available.
// Avoid pins already used for output or special functions (e.g., UART0 TX/RX).
const int inputPins[] = {34, 35, 36, 39, 23}; // Example: Using 4 input-only pins + GPIO23
const int numInputPins = sizeof(inputPins) / sizeof(inputPins[0]); // Should be 5

// --- Handler for incoming data to CONTROL outputs ---
void handleUpdate() {
  // Check if the request method is POST and if there's plain text data
  if (server.method() == HTTP_POST && server.hasArg("plain")) {
    String receivedData = server.arg("plain"); // Get the plain text body
    Serial.print("Received data for output control: ");
    Serial.println(receivedData);

    // --- Data Validation ---
    if (receivedData.length() == numOutputPins) { // Check if the length matches expected (13)
      bool validData = true;
      for (int i = 0; i < receivedData.length(); i++) {
        if (receivedData[i] != '0' && receivedData[i] != '1') {
          validData = false;
          break;
        }
      }

      if (validData) {
        // Control GPIO pins based on the received string
        for (int i = 0; i < numOutputPins; i++) {
          if (i < (sizeof(outputPins) / sizeof(outputPins[0]))) {
            int pinState = (receivedData[i] == '1') ? HIGH : LOW;
            digitalWrite(outputPins[i], pinState);
            Serial.printf("Set Output Pin %d (%d) to %s\n", i + 1, outputPins[i], (pinState == HIGH) ? "HIGH" : "LOW");
          }
        }
        server.send(200, "text/plain", "Output data received successfully!");
      } else {
        Serial.println("Error: Invalid characters in output data.");
        server.send(400, "text/plain", "Invalid output data format: Only '0' or '1' allowed.");
      }
    } else {
      Serial.print("Error: Invalid output data length. Expected ");
      Serial.print(numOutputPins);
      Serial.print(", Got ");
      Serial.println(receivedData.length());
      server.send(400, "text/plain", "Invalid output data length. Expected 13 characters.");
    }
  } else {
    Serial.println("Error: Invalid request format for /update.");
    server.send(400, "text/plain", "Invalid request for /update. Use POST with plain text body.");
  }
}

// --- Handler to GET input pin states ---
void handleGetStates() {
  if (server.method() != HTTP_GET) {
    server.send(405, "text/plain", "Method Not Allowed");
    return;
  }

  String pinStates = ""; // String to hold the pin states (e.g., "10110")

  Serial.print("Reading input pins: ");
  for (int i = 0; i < numInputPins; i++) {
    int state = digitalRead(inputPins[i]);
    pinStates += (state == HIGH) ? '1' : '0';
    Serial.printf("Pin %d (%d) = %d; ", i + 1, inputPins[i], state);
  }
  Serial.println();

  Serial.print("Sending states: ");
  Serial.println(pinStates);

  server.send(200, "text/plain", pinStates);
}

// --- Handler for root URL (Optional) ---
void handleRoot() {
  String html = "<html><body><h1>ESP32 Server Running</h1>";
  html += "<p>Send POST requests to /update (expects ";
  html += String(numOutputPins);
  html += " '0' or '1' chars) to control outputs.</p>";
  html += "<p>Send GET requests to /getStates to read ";
  html += String(numInputPins);
  html += " input pin states.</p>";
  html += "</body></html>";
  server.send(200, "text/html", html);
}

// --- Handler for Not Found ---
void handleNotFound() {
  server.send(404, "text/plain", "Not Found");
}

void setup() {
  Serial.begin(115200);
  Serial.println("\nESP32 Web Server Starting...");

  // Configure OUTPUT Pins
  Serial.println("Configuring output pins...");
  for (int i = 0; i < numOutputPins; i++) {
    pinMode(outputPins[i], OUTPUT);
    digitalWrite(outputPins[i], LOW);
  }
  Serial.println("Output pins configured.");

  // Configure INPUT Pins
  Serial.println("Configuring input pins...");
  for (int i = 0; i < numInputPins; i++) {
    // Use INPUT_PULLUP if switches connect the pin to GND when active.
    // Use INPUT if using external pull-up/pull-down resistors or active sensors.
    pinMode(inputPins[i], INPUT_PULLUP);
    Serial.printf("Input Pin %d (%d) configured.\n", i + 1, inputPins[i]);
  }
  Serial.println("Input pins configured.");

  // Connect to Wi-Fi
  Serial.printf("Connecting to %s ", ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi connected!");
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());

  // Setup Web Server Routes
  server.on("/", HTTP_GET, handleRoot);
  server.on("/update", HTTP_POST, handleUpdate);
  server.on("/getStates", HTTP_GET, handleGetStates);
  server.onNotFound(handleNotFound);

  // Start Server
  server.begin();
  Serial.println("HTTP server started. Listening for requests...");
}

void loop() {
  server.handleClient();
}
```

</details>

---

## Getting Started

### Prerequisites

- **Flutter SDK** compatible with Dart SDK `^3.7.2` ([Install Flutter](https://docs.flutter.dev/get-started/install))
- **ESP32 development board**
- **Arduino IDE** with ESP32 board support installed
- Both the ESP32 and the device running the Flutter app connected to the **same local Wi-Fi network**

### 1. Flash the ESP32

1. Open the reference sketch above in the Arduino IDE.
2. Replace `YOUR_WIFI_SSID` and `YOUR_WIFI_PASSWORD` with your local Wi-Fi credentials.
3. Upload the sketch to your ESP32 board.
4. Open the Serial Monitor at **`115200` baud** and note the printed IP address (`WiFi.localIP()`).

### 2. Run the Flutter Application

```bash
# Clone the repository
git clone https://github.com/omarek386/esp32_app.git
cd esp32_app

# Install Flutter packages
flutter pub get

# Run on a connected device or emulator
flutter run
```

### 3. Configure IP Address & Pin Counts

- **At Runtime:** Enter your ESP32's IP address into the **ESP32 IP Address** text field in the app. Input polling automatically restarts for the new address.
- **Default IP Address:** Change `AppStrings.defaultIpAddress` in [`lib/core/constants/app_strings.dart`](lib/core/constants/app_strings.dart).
- **Pin Counts / Endpoints:** Adjust `numberOfOutputPins`, `numberOfInputPins`, `updatePath`, or `getStatesPath` in [`lib/core/injection/injection_container.dart`](lib/core/injection/injection_container.dart) (keeping them aligned with your ESP32 sketch).

> [!NOTE]
> **Local HTTP Networking:** Android is preconfigured to allow local cleartext HTTP traffic via [`android/app/src/main/res/xml/network_security_config.xml`](android/app/src/main/res/xml/network_security_config.xml). If targeting iOS with a local `http://` ESP32 IP, configure App Transport Security (`NSAppTransportSecurity`) in [`ios/Runner/Info.plist`](ios/Runner/Info.plist) as needed.

### 4. Static Analysis

```bash
flutter analyze
```

---

## Project Structure

```text
esp32_app/
├── lib/
│   ├── main.dart                                      # Entry point, runZonedGuarded error logging, BlocProvider
│   ├── core/
│   │   ├── constants/app_strings.dart                 # UI labels, status strings, default IP & /update path
│   │   ├── error/failures.dart                        # Failure, ESP32CommunicationFailure, InvalidIpAddressFailure
│   │   └── injection/injection_container.dart         # GetIt DI setup (13 output pins, 5 input pins, HTTP client)
│   ├── domain/
│   │   ├── entities/pin_state.dart                    # Immutable PinState model (pinNumber, isOn)
│   │   ├── repositories/esp32_repository.dart         # Abstract ESP32Repository interface
│   │   └── usecases/
│   │       ├── get_input_pin_states.dart              # Fetches input pin states from repository
│   │       └── send_pin_states.dart                   # Sends output pin states to repository
│   ├── data/
│   │   ├── datasources/esp32_data_source.dart         # HTTP POST /update & GET /getStates (5s timeout)
│   │   └── repositories/esp32_repository_impl.dart    # Maps List<PinState> <-> binary '0'/'1' strings
│   └── presentation/
│       ├── bloc/pin_controller.dart                   # PinCubit, PinCubitState, PinControlStatus, timers
│       ├── screens/pin_control_screen.dart            # Responsive phone/tablet control & monitoring screen
│       └── widgets/
│           ├── input_pin_indicator.dart               # LED indicator card for input pins (HIGH / LOW)
│           └── pin_toggle_card.dart                   # Switch card for output pins
├── assets/
│   └── small-logo.png                                 # AppBar logo asset
├── android/
│   └── app/src/main/
│       ├── AndroidManifest.xml                        # INTERNET permission, AIET ESP32 label, security config ref
│       └── res/xml/network_security_config.xml        # Cleartext HTTP configuration for local ESP32 server
├── ios/ • linux/ • macos/ • web/ • windows/           # Flutter platform runner scaffolds
├── test/
│   ├── data/
│   │   ├── datasources/esp32_data_source_test.dart    # Data source HTTP unit tests
│   │   └── repositories/esp32_repository_impl_test.dart
│   ├── domain/usecases/send_pin_states_test.dart
│   └── widget_test.dart
├── analysis_options.yaml                              # flutter_lints static analysis configuration
└── pubspec.yaml                                       # Package metadata, dependencies, and asset registry
```

---

## Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [ESP32 Documentation (ESP-IDF)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)
- [Arduino-ESP32 WebServer Library](https://github.com/espressif/arduino-esp32/tree/master/libraries/WebServer)

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=110&section=footer" width="100%" alt="Footer Wave" />
</div>
