# Laughing Pig Solar Monitor

Centralized monitoring, telemetry, and data logging system for the **Laughing Pig** solar power generation, battery storage, and energy management installation.

---

## ☀️ System Overview

The Laughing Pig Solar Monitor is designed to aggregate real-time telemetry, track system health, and log historical performance across all power generation, storage, and conversion hardware on site.

The monitored setup is a robust hybrid / off-grid solar energy infrastructure featuring:
- **DC Solar Generation**: Dual MidNite Solar Classic MPPT charge controllers (Classic #1 & Classic #2)
- **AC Solar Generation**: SMA Sunny Boy 4000-US string inverter (AC-coupled, located at Shop, feeding through an autoformer to Main House)
- **Battery Storage & Power Conditioning**: SMA Sunny Island 4548 / 6048 inverter-charger(s)
- **Energy Storage System (ESS)**: 2× Discover Helios ESS lithium batteries (Firmware `v4.13.0`) managed via the Discover LYNK II gateway (Firmware `v2.8.0 RC0`)
- **AC Load & Sub-Panel Monitoring**: eGauge EG3010 multi-channel energy meter monitoring 120V circuits for Main House load (CT S1) and Shop load (CT S3)
- **Field Bus & Communications**: SMA Sunny WebBox (RS485), Modbus TCP/RTU, CAN interfaces, and eGauge HTTP/XML API
- **Central Telemetry & Storage**: Synology NAS hosting an MQTT broker, containerized services, and long-term logging

```mermaid
flowchart TD
    subgraph Generation ["Power Generation"]
        PV_DC["PV Array (DC)"] --> Classic1["MidNite Classic #1 (.129)"]
        PV_DC --> Classic2["MidNite Classic #2 (.130)"]
        PV_AC["PV Array (AC at Shop)"] --> SunnyBoy["SMA Sunny Boy 4000"]
    end

    subgraph Storage ["Energy Storage & Management"]
        Discover["2× Discover Helios ESS Batteries (v4.13.0)"] <-->|CANbus| LYNK["Discover LYNK II Gateway (.128 / v2.8.0)"]
        LYNK <-->|CAN / Closed Loop| SunnyIsland["SMA Sunny Island 6048"]
        Classic1 <-->|DC Bus| Discover
        Classic2 <-->|DC Bus| Discover
        SunnyIsland <-->|DC Bus| Discover
    end

    subgraph AC_Distribution ["AC Distribution & Sub-Metering"]
        SunnyBoy -->|240V AC| Autoformer["Autoformer"]
        Autoformer -->|120V AC Bus| HouseLoads["Main House Loads (120V)"]
        SunnyIsland <-->|AC Bus| HouseLoads
        SunnyIsland <-->|AC Bus| ShopLoads["Shop Loads (120V)"]
        
        eGauge["eGauge EG3010 (.126)"] -.->|CT S1 (120V 1-cond)| HouseLoads
        eGauge -.->|CT S3 (120V 1-cond)| ShopLoads
    end

    subgraph Comms ["Communications & Monitoring"]
        WebBox["SMA Sunny WebBox (.127)"] ---|RS485| SunnyBoy
        WebBox ---|RS485 / Modbus| SunnyIsland
        
        Classic1 -->|Modbus TCP| Collector["Collector Service / Daemon"]
        Classic2 -->|Modbus TCP| Collector
        WebBox -->|Modbus TCP / RPC| Collector
        LYNK -.->|Telemetry / Relays| Collector
        eGauge -->|HTTP XML API / Modbus| Collector
        
        Collector -->|MQTT Pub| SynoMQTT["Synology NAS (MQTT Broker :1883)"]
        SynoMQTT --> Dashboards["Dashboards / Home Assistant / InfluxDB"]
    end
```

---

## 🔌 Monitored Hardware & Communication Interfaces

| Component | Role | Network / IP Address | MAC Address & Hardware Info | Interface & Protocol |
| :--- | :--- | :--- | :--- | :--- |
| **eGauge EG3010** | AC Energy Meter & Load Sub-Metering | `192.168.42.126`<br>(Static IP) | `F8:2F:5B:01:33:F4`<br>(eGauge Systems LLC) | • HTTP XML/JSON API (`/cgi-bin/egauge?inst`)<br>• CT **S1**: Main House Load (120V, single conductor)<br>• CT **S3**: Shop Feeder (120V, single conductor; SB4000 located here, passes through autoformer)<br>• **Farm Load Formula**: `((SB4000 Pac) - S3) + S1` where `abs(SB4000 Pac - S3)` is always positive<br>• Modbus TCP (Port 502) |
| **SMA Sunny WebBox** | SMA Communications Gateway & Data Logger | `192.168.42.127` | `00:40:AD:29:16:70`<br>(SMA Regelsysteme GmbH) | • HTTP Web UI (Port 80)<br>• Modbus TCP (Port 502, Unit ID `1`)<br>• JSON-RPC API (`/rpc`)<br>• FTP (Port 21), Telnet (Port 23) |
| **SMA Sunny Island 6048-US** | Battery Inverter-Charger & System Master | Via WebBox (`192.168.42.127`) | Key: `SI6048UM:1260044199`<br>S/N: `1260044199` | • Modbus TCP via WebBox (Port 502, Unit ID `2`)<br>• Direct RS485 Field Bus |
| **SMA Sunny Boy 4000-US** | AC-coupled PV Inverter (Located at Shop) | Via WebBox (`192.168.42.127`) | Key: `WR40U08E:2000702586`<br>S/N: `2000702586`<br>(Type: `8007`) | • Modbus TCP via WebBox (Port 502, Unit ID `4`)<br>• RS485 Piggy-Back to WebBox<br>• Feeds through autoformer to Main House |
| **Discover LYNK II & 2× Helios ESS** | Battery Management & Energy Storage | `192.168.42.128` | `70:B3:D5:6F:17:A0`<br>(Discover Energy Systems)<br>• LYNK II FW: `v2.8.0 RC0`<br>• 2× Helios FW: `v4.13.0` | • Ethernet / LYNK Access (`v2.8.1.0`) & Cloud<br>• CANopen / SMA CAN closed-loop to Sunny Island<br>• Programmable Relays |
| **MidNite Solar Classic #1** | DC-coupled MPPT Charge Controller | `192.168.42.129` | `60:1D:0F:00:11:32`<br>(Midnite Solar) | • Modbus TCP (Port 502, Unit ID `1`)<br>• Holding registers starting at `4115` |
| **MidNite Solar Classic #2** | DC-coupled MPPT Charge Controller | `192.168.42.130` | `60:1D:0F:00:15:34`<br>(Midnite Solar) | • Modbus TCP (Port 502, Unit ID `1`)<br>• Holding registers starting at `4115` |
| **Synology NAS** | Central Telemetry Hub & Storage | `192.168.42.184` | `90:09:D0:93:49:B8`<br>(Synology Incorporated) | • **MQTT Broker (Port 1883)**<br>• DSM 7.x Management (Ports 5000 / 5001)<br>• Web Station (Ports 80 / 443)<br>• SSH (Port 22) |


---

## 📁 Repository Structure

```text
Laughing Pig Solar Monitor/
├── config/
│   ├── config.yaml               # Modbus IPs, Unit IDs, poll intervals, MQTT settings
│   └── .env.example              # Environment variable overrides
├── src/
│   ├── __init__.py
│   ├── main.py                   # Application entrypoint & background scheduler
│   ├── config.py                 # Pydantic configuration loader
│   ├── modbus/
│   │   ├── __init__.py
│   │   ├── client.py             # Robust Modbus TCP connection manager
│   │   ├── classic.py            # MidNite Solar Classic register parser
│   │   └── sma.py                # SMA WebBox (Sunny Island & Sunny Boy) parser
│   ├── storage/
│   │   ├── __init__.py
│   │   ├── database.py           # SQLite time-series schema & query helpers
│   │   └── models.py             # Data models for snapshots & daily summaries
│   ├── mqtt/
│   │   ├── __init__.py
│   │   └── publisher.py          # MQTT publisher & Home Assistant Auto-Discovery
│   └── web/
│       ├── __init__.py
│       ├── app.py                # FastAPI server (API endpoints + static hosting)
│       ├── static/
│       │   ├── css/style.css     # Clean modern dark-mode responsive styling
│       │   └── js/dashboard.js   # Live power flow diagram, gauges, and charts
│       └── templates/
│           └── index.html        # Main dashboard page
├── data/                         # SQLite database storage (mounted in Docker)
├── Documentation/                 # Technical manuals, register maps, software, and firmware
│   ├── Discover Energy Systems Documentation, Software and Firmware/
│   │   ├── 800-0010 (LYNK CANopen Interface Technical Reference Manual) - Rev D.pdf
│   │   ├── 800-0013-aebus-protocol-technical-manual.pdf
│   │   ├── 805-0090-helios-ess-manual.pdf
│   │   ├── 855-0021-new-closed-loop-algorithm.pdf
│   │   ├── 855-0024-dynamic-current-configuration.pdf
│   │   ├── 860-0059-lynk-cloud-setup-guide.pdf
│   │   ├── des-lynk-2-operating-manual.pdf
│   │   ├── des-lynk-2-relay-manual.pdf
│   │   ├── des-lynk-2-sma-manual.pdf
│   │   ├── lynk-serial-can-interface-technical-reference.pdf
│   │   ├── gen-4-battery-firmware-4-13-0/
│   │   ├── lynk-firmware-2-8-0/
│   │   └── lynk-access-setup-2-8-1-win64/
│   ├── eGauge/
│   │   ├── eg30xx-booklet.pdf
│   │   └── egauge configuration guide.pdf
│   ├── Midnite Power Documentation, Software and Firmware/
│   │   ├── 10-001-1_REV-V_Classic_Manual21FEB2023.pdf
│   │   ├── classic_register_map_Rev-C5-December-8-2013.pdf
│   │   └── 2193Classic_2186MNGP/
│   ├── SMA Documentation, Software and Firmware/
│   │   ├── 485PB-SB-NR-IEN101311 System Monitoring Card.pdf
│   │   ├── SI-Modbus-BA-en-12.pdf
│   │   ├── SI4548-6048 Operating Manual-US-BE-en-21W.pdf
│   │   ├── SMA-Sunny-Boy-3000-3800-4000.pdf
│   │   ├── SWebBox-BA-en-36.pdf
│   │   └── WEBBOX-MODBUS-TB-en-19.pdf
│   └── Synology/
│       └── Syno_UsersGuide_NAServer_7_4_enu.pdf
├── docker-compose.yml            # Synology Container Manager ready compose definition
├── Dockerfile                    # Lightweight Python 3.12 container definition
├── requirements.txt              # Minimal dependencies
└── README.md                     # Project documentation and architectural overview
```

---

## 🚀 Quick Start & Deployment

### Option A: Running on Synology NAS (Docker Compose)
1. **Copy Files to NAS**:
   Copy this repository directory (`Laughing Pig Solar Monitor`) to your Synology NAS, for example under `/volume1/docker/solar-monitor`.
2. **Launch with Synology Container Manager**:
   - Open **Container Manager** in DSM.
   - Go to **Project** -> **Create**.
   - Set Project Name: `laughing-pig-solar`.
   - Set Path: `/volume1/docker/solar-monitor`.
   - Select the `docker-compose.yml` file and click **Build and Start**.
3. **Alternatively via SSH**:
   ```bash
   cd /volume1/docker/solar-monitor
   docker compose up -d --build
   ```
4. **Access the Dashboard**:
   Open your browser to `http://192.168.42.184:8050`.

---

### Option B: Running Locally (Windows Workstation)
1. Install dependencies:
   ```powershell
   python -m pip install -r requirements.txt
   ```
2. Start the service:
   ```powershell
   python -m src.main
   ```
3. Open `http://localhost:8050` in your web browser.

---

## 📚 Technical Reference Library

All relevant hardware manuals and register definitions are indexed in the [`Documentation/`](Documentation/) directory:

### MidNite Solar
- **[Classic Charge Controller Manual](Documentation/Midnite%20Power%20Documentation,%20Software%20and%20Firmware/10-001-1_REV-V_Classic_Manual21FEB2023.pdf)**: User manual and installation guide.
- **[Classic Register Map](Documentation/Midnite%20Power%20Documentation,%20Software%20and%20Firmware/classic_register_map_Rev-C5-December-8-2013.pdf)**: Complete Modbus registers for querying telemetry over Ethernet or serial.
- **Firmware & Software**: `2193Classic_2186MNGP/` (Classic Programmer, Classic 150/200/250/250KS rev 2193 firmware, MNGP rev 2186, and USB drivers).

### SMA Solar Technology
- **[Sunny Island 4548 / 6048 Operating Manual](Documentation/SMA%20Documentation,%20Software%20and%20Firmware/SI4548-6048%20Operating%20Manual-US-BE-en-21W.pdf)**: Operation and wiring guide.
- **[Sunny Island Modbus Technical Description](Documentation/SMA%20Documentation,%20Software%20and%20Firmware/SI-Modbus-BA-en-12.pdf)**: Modbus profile, data types, and register addresses for Sunny Island.
- **[Sunny Boy 3000 / 3800 / 4000 Manual](Documentation/SMA%20Documentation,%20Software%20and%20Firmware/SMA-Sunny-Boy-3000-3800-4000.pdf)**: PV inverter operational specifications.
- **[Sunny Boy RS485 Communication Card](Documentation/SMA%20Documentation,%20Software%20and%20Firmware/485PB-SB-NR-IEN101311%20System%20Monitoring%20Card.pdf)**: Piggy-back card wiring and configuration.
- **[Sunny WebBox Operating Manual](Documentation/SMA%20Documentation,%20Software%20and%20Firmware/SWebBox-BA-en-36.pdf)**: WebBox interface, network setup, and logging configuration.
- **[Sunny WebBox Modbus Guide](Documentation/SMA%20Documentation,%20Software%20and%20Firmware/WEBBOX-MODBUS-TB-en-19.pdf)**: Polling SMA devices through the WebBox Modbus gateway.

### Discover Energy Systems (Battery & LYNK II Gateway)
- **[Discover LYNK II Operating Manual](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/des-lynk-2-operating-manual.pdf)**: Overview, hardware ports, and operational setup.
- **[Discover LYNK II SMA Integration Manual](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/des-lynk-2-sma-manual.pdf)**: Closed-loop CAN integration between Discover batteries and SMA Sunny Island.
- **[Discover LYNK II Relay Manual](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/des-lynk-2-relay-manual.pdf)**: Programmable relay configuration for load shedding and generator start/stop.
- **[Helios ESS Manual](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/805-0090-helios-ess-manual.pdf)**: Helios Energy Storage System manual.
- **[New Closed-Loop Algorithm](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/855-0021-new-closed-loop-algorithm.pdf)** & **[Dynamic Current Configuration](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/855-0024-dynamic-current-configuration.pdf)**: Application notes for closed-loop charging behavior.
- **[AEbus Protocol Technical Manual](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/800-0013-aebus-protocol-technical-manual.pdf)**: Discover AEbus communication protocol specification.
- **[LYNK CANopen Interface Technical Reference](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/800-0010%20(LYNK%20CANopen%20Interface%20Technical%20Reference%20Manual)%20-%20Rev%20D.pdf)**: CANopen object dictionary and protocol details.
- **[LYNK Serial CAN Technical Reference](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/lynk-serial-can-interface-technical-reference.pdf)**: Serial-to-CAN messaging specifications.
- **[LYNK Cloud Setup Guide](Documentation/Discover%20Energy%20Systems%20Documentation,%20Software%20and%20Firmware/860-0059-lynk-cloud-setup-guide.pdf)**: Cloud connection and remote monitoring setup.
- **Firmware & Software**: Gen 4 Battery Firmware `v4.13.0`, LYNK II Firmware `v2.8.0 RC0`, and LYNK Access `v2.8.1.0` (Windows x64).

### eGauge Systems
- **[eGauge EG30xx Owner's Booklet](Documentation/eGauge/eg30xx-booklet.pdf)**: Hardware installation and CT wiring overview.
- **[eGauge Configuration Guide](Documentation/eGauge/egauge%20configuration%20guide.pdf)**: Channel, register, and network configuration guide.

### Synology NAS & Infrastructure
- **[Synology NAS User's Guide (DSM 7.4)](Documentation/Synology/Syno_UsersGuide_NAServer_7_4_enu.pdf)**: Administration, package management, container deployment, and storage configuration.

---

## 🗺️ Planned Future Enhancements ([`TODO.md`](TODO.md))

1. **Combined Solar PV Generation Detail Page**: Update the main dashboard's **Solar PV Generation** card so clicking into it opens a unified view displaying **both MidNite Solar Classic charge controllers (Classic #1 & Classic #2) and the SMA Sunny Boy 4000 (SB4000)** together on one page.
2. **Public Mobile Power Flow Page (Cloudflare)**: Publish a locked-down public webpage showing only the mobile Power Flow view (via Cloudflare Worker "Push-to-Cloud" or Cloudflare Tunnel `cloudflared`). See [`TODO.md`](TODO.md) for full details.
