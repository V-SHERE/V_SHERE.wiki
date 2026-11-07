#  Architecture and Networking

This document provides an in-depth technical overview of the architecture and networking mechanisms powering **V-Shere**. The application relies on a decoupled, peer-to-peer (P2P) local client-server model built entirely using Dart's native `dart:io` and asynchronous processing.

---

##  High-Level Architecture

V-Shere operates without any central cloud servers or internet connection. Instead, every instance of the app running on a device functions simultaneously as both a **Client** (sender) and a **Server** (receiver) within the local Wi-Fi network.

```text
┌─────────────────┐       UDP Broadcast / Subnet Scan       ┌─────────────────┐
│   Sender Node   │ ─────────────────────────────────────►  │  Receiver Node  │
│  (Client App)   │                                         │ (HTTP Server)   │
└─────────────────┘                                         └─────────────────┘
         │                                                           │
         └──────────────────► HTTP POST (/upload) ───────────────────┘
                     (Direct Stream File Transfer)