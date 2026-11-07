# 📂 Project Structure

This document outlines the directory layout and source file organization of the **V-Shere** codebase. The project follows standard Flutter clean architecture practices, separating UI screens from core networking and data services.

---

## 🌳 Directory Layout

```text
v_shere/
│
├── lib/                      # Main source code directory
│   ├── screens/              # User interface screens and views
│   │   ├── home_screen.dart   # Dashboard navigation and status overview
│   │   ├── receive_screen.dart# Receiver state management and storage settings
│   │   └── send_screen.dart   # File picker, peer discovery UI, and batch transfer logic
│   │
│   ├── services/             # Core business logic and hardware integration
│   │   └── transfer_service.dart # Local HTTP server, UDP discovery sockets, and client streams
│   │
│   └── main.dart             # Application entry point, system UI styling, and Material 3 theme
│
├── android/                  # Android-specific configuration and build files
├── ios/                      # iOS-specific configuration and build files
├── windows/                  # Windows desktop integration files
├── macos/                    # macOS desktop integration files
├── linux/                    # Linux desktop integration files
├── test/                     # Automated unit and widget tests
├── pubspec.yaml              # Package dependencies and asset configuration
└── README.md                 # Project README and quick documentation