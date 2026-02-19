# Grundfos Summer Run

## Project Overview
The Grundfos Summer Run project is a mobile application developed using Flutter, designed to communicate with an ESP32 WROOM microcontroller. This application aims to provide users with an intuitive interface to interact with the hardware, enabling various functionalities related to the Grundfos Summer Run initiative.

## Directory Structure
```
Grundfos_summer_run
├── android
│   ├── app
│   │   ├── build.gradle
│   │   └── src
│   │       └── main
│   │           ├── AndroidManifest.xml
│   │           └── kotlin
│   │               └── MainActivity.kt
│   └── build.gradle
├── ios
│   └── Runner.xcodeproj
├── lib
│   └── main.dart
├── test
│   └── widget_test.dart
├── pubspec.yaml
├── pubspec.lock
├── analysis_options.yaml
└── README.md
```

## Setup Instructions
1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/Grundfos_summer_run.git
   cd Grundfos_summer_run
   ```

2. **Install Dependencies**
   Make sure you have Flutter installed on your machine. Then run:
   ```bash
   flutter pub get
   ```

3. **Run the Application**
   To run the application on an emulator or connected device, use:
   ```bash
   flutter run
   ```

## Features
- User-friendly interface for interacting with the ESP32 WROOM.
- Real-time data communication between the app and the hardware.
- Customizable settings for user preferences.

## Usage Guidelines
- Ensure that the ESP32 is powered and connected to the same network as your mobile device.
- Follow the on-screen instructions within the app to set up and configure the connection.

## Contributing
Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## License
This project is licensed under the MIT License - see the LICENSE file for details.