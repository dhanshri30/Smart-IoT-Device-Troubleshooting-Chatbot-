# 🤖 Smart IoT Device Troubleshooting Chatbot

A single-page AI-powered chatbot for diagnosing and resolving smart IoT device issues. Built with **IBM watsonx Orchestrate** and **Retrieval-Augmented Generation (RAG)** to deliver fast, accurate, step-by-step troubleshooting guidance.

---

## 🚀 Live Demo

Open `smart-iot-device-troubleshooting-chatbot.html` directly in any modern browser — no server or build step required.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 **RAG-Powered Answers** | Retrieves relevant context from a structured IoT knowledge base before generating a response |
| 🛠️ **Step-by-Step Guidance** | Breaks down complex fixes into numbered, beginner-friendly steps |
| 📚 **500+ Knowledge Articles** | Covers a wide range of IoT devices and failure scenarios |
| 📱 **Multi-Device Support** | Smart Sensors, Gateway Hubs, Cameras, Thermostats, Smart Plugs, Edge Controllers, Smart Locks, Wearables |
| 💬 **Context-Aware Chat** | Supports follow-up questions within the same conversation |
| 🌐 **Connectivity Diagnosis** | Specialised in Wi-Fi drops, MQTT disconnects, pairing failures, and cloud sync issues |
| ⚙️ **Firmware Assistance** | Handles OTA update failures, rollback guidance, and version conflicts |
| 📡 **24/7 AI Availability** | Always-on via IBM watsonx Orchestrate cloud infrastructure |

---

## 🖼️ Interface Overview

```
┌─────────────────────────────────────────────────────────────┐
│  Smart IoT Device Troubleshooting Chatbot  [RAG] [● Online] │
├──────────────────┬──────────────────────────────────────────┤
│                  │  ℹ Info Banner                           │
│  Supported       │  Feature Chips                           │
│  Devices         │                                          │
│                  │  How It Works Card                       │
│  Troubleshoot    │   1. Describe your issue                 │
│  by Topic        │   2. RAG searches knowledge base         │
│                  │   3. Get step-by-step guidance           │
│  Common Issues   │   4. Ask follow-up questions             │
│                  │                                          │
│  How It Works    │  Stats: 500+ Articles · 50+ Devices      │
│                  │                           [💬 Chat]      │
└──────────────────┴──────────────────────────────────────────┘
```

---

## 🧠 Supported Device Categories

- **Smart Sensors** — temperature, humidity, motion, door/window
- **Gateway Hubs** — protocol bridges, local mesh controllers
- **Smart Cameras** — IP cameras, NVR systems, doorbell cameras
- **Smart Thermostats** — HVAC controllers, zone managers
- **Smart Plugs & Switches** — energy monitors, relay controllers
- **Edge Controllers** — local compute nodes, industrial IoT gateways
- **Smart Locks & Doors** — keypad/NFC locks, access control panels
- **Wearable Devices** — health monitors, location trackers

---

## 🔧 Troubleshooting Domains

1. **Connectivity** — Wi-Fi drops, MQTT disconnects, cloud sync failures
2. **Configuration** — provisioning errors, pairing failures, factory reset
3. **Firmware** — OTA update failures, rollback, version mismatches
4. **Protocols** — MQTT, CoAP, Zigbee, Z-Wave, Matter configuration
5. **Home Automation** — scene automation, rules engine, platform integration

---

## 🏗️ Architecture

```
User Input (plain English)
       │
       ▼
IBM watsonx Orchestrate Agent
       │
       ├──► RAG Retrieval ──► IoT Knowledge Base (500+ articles)
       │                            │
       │          ◄─────────────────┘
       │     (relevant context)
       │
       ▼
   LLM Generation
       │
       ▼
Step-by-step troubleshooting response
```

### Technology Stack

| Layer | Technology |
|---|---|
| **AI Platform** | IBM watsonx Orchestrate |
| **Search Method** | Retrieval-Augmented Generation (RAG) |
| **Frontend** | HTML5, CSS3 (single-file, zero dependencies) |
| **Deployment** | IBM Cloud (`au-syd` region) |
| **Chat Widget** | watsonx Orchestrate Web Chat SDK |

---

## 📦 Project Structure

```
Smart-IoT-Device-Troubleshooting-Chatbot/
├── smart-iot-device-troubleshooting-chatbot.html   # Full single-page app
└── README.md                                        # Project documentation
```

---

## 🛠️ Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, Safari)
- Internet connection (to reach IBM watsonx Orchestrate cloud)

### Run Locally
```bash
# Clone the repository
git clone https://github.com/dhanshri30/Smart-IoT-Device-Troubleshooting-Chatbot-.git

# Open the app
cd Smart-IoT-Device-Troubleshooting-Chatbot-
start smart-iot-device-troubleshooting-chatbot.html   # Windows
open  smart-iot-device-troubleshooting-chatbot.html   # macOS
```

No npm install, no build step, no server — just open and use.

---

## 💡 Example Queries

- *"My gateway hub won't connect to Wi-Fi"*
- *"Firmware update keeps failing on my sensor"*
- *"MQTT broker keeps disconnecting every few minutes"*
- *"Smart thermostat showing calibration error"*
- *"Edge controller has high latency readings"*
- *"Device pairing fails every time I try"*

---

## 📊 Stats

| Metric | Value |
|---|---|
| Knowledge Articles | 500+ |
| Supported Device Types | 50+ |
| Issue Domains | 5 |
| AI Availability | 24 / 7 |

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Made with ❤️ using IBM watsonx Orchestrate</p>
