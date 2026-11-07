# 🌟 V-Shere Project Home

Welcome to the official Wiki of **V-Shere** — a fast, secure, and cross-platform local peer-to-peer (P2P) file-sharing application built with **Flutter**. 

V-Shere enables users to seamlessly transfer photos, videos, applications, and documents directly between devices connected to the same local Wi-Fi network without requiring an active internet connection.

---

## 📌 Quick Navigation

* **[Architecture and Networking](Architecture-and-Networking)**: Deep dive into the core networking logic, UDP discovery broadcasting, and lightweight HTTP server handling.
* **[Getting Started](Getting-Started)**: Step-by-step guide on how to clone, configure, and run the project locally for development.
* **[Project Structure](Project-Structure)**: Overview of the repository layout, screens, and service modules.

---

## 🚀 Key Features & Capabilities

* **Zero Internet Required**: Operates entirely over local network infrastructure (`dart:io` sockets and HTTP streams).
* **Automatic Peer Discovery**: Instantly detects nearby devices using UDP broadcasting beacons (`discoveryPort: 4042`) combined with active concurrent HTTP subnet scanning.
* **Cross-Platform Compatibility**: Designed to run smoothly across **Windows, Android, iOS, macOS, and Linux**.
* **Direct Manual Connection**: Connect to target receivers instantly using custom device names, local IP addresses, or configurable port numbers (`4040` / `4041`).
* **Multi-File Selection & Batch Transfer**: Select multiple files simultaneously with real-time transfer progress tracking and automatic file-type categorization.
* **Modern Material 3 UI**: Styled with a sleek, developer-friendly dark theme (`#060A12` scaffold background, cyan and purple accents).

---

##  Core Architecture Overview

V-Shere utilizes a decoupled local client-server model implemented entirely in Dart:
1. **Receiver Node**: Binds to a local HTTP server (`HttpServer` on port `4040` or `4041`) to accept incoming file streams (`POST /upload`) and save them securely to the device's storage directory.
2. **Discovery Responder**: Listens for UDP discovery packets and broadcasts node availability (`V_SHERE_ANNOUNCE`) across the local subnet.
3. **Sender Client**: Resolves peer addresses, manages file queues using `file_picker`, and streams file payloads efficiently using `HttpClient`.

---

##  Contributing & Community

Contributions, bug reports, and feature requests are welcome! Feel free to check out the repository issues or submit pull requests to help improve V-Shere.