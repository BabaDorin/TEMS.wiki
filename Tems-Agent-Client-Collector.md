## Context
Tems Agent Client Collector (Tems ACC) is a suite of two client (also referred to as edge) applications, installed on each remote-manageable computer:
- A background service for collecting and analysing system parameters
- A desktop application with user-friendly UI for interracting with ACC, Remote Desktop or TEMS system.

## High Level Diagram
<img width="500" height="300" alt="mermaid-drawing" src="https://github.com/user-attachments/assets/a2188c24-4e73-4443-aeb6-3692375aba48" />
<details>
<summary>
View mermaid
</summary>
    flowchart TB
    
    subgraph Device ["Device (Windows/macOS/Linux)"]
        UI["ACC UI<br/>(Tray App)"]
        Service["ACC Background Service<br/>(Worker Service)"]
        
        Service <-->|"IPC"| UI
    end
    
    subgraph Cloud ["TEMS Cloud"]
        API["TEMS API"]
    end
    
    Service -->|"HTTPS<br/>(Properties, Metrics, Security)"| API
    API -->|"SSE<br/>(Notifications, Config, Sessions, Alerts)"| Service
</details>

## Components & technology stack
<details>
<summary>ACC Background Service</summary>

A cross-platform . NET Worker Service that runs with elevated privileges.  Collects system data (properties, metrics, security events) and sends it to TEMS API via HTTPS. Maintains an SSE connection to receive real-time updates from TEMS. Communicates with ACC UI via IPC.

| Purpose | Tool |
|---------|------|
| Framework | .NET 8 Worker Service |
| Scheduling | Quartz.NET |
| HTTP Client | HttpClient (built-in) |
| Local Storage | SQLite |
| IPC | Named Pipes (Windows) / Unix Sockets (macOS, Linux) |

</details>

<details>
<summary>ACC UI</summary>

A cross-platform desktop application that runs in the system tray.  Displays notifications, warnings, and recommendations to the user. Shows remote session consent dialogs. Receives data from ACC Background Service via IPC. 

| Purpose | Tool |
|---------|------|
| Framework | Avalonia UI |
| Pattern | MVVM (CommunityToolkit. Mvvm) |
| System Tray | Avalonia. Desktop (built-in) |
| IPC | Named Pipes (Windows) / Unix Sockets (macOS, Linux) |

</details>

<details>
<summary>TEMS API</summary>

The cloud backend that receives and stores data from all managed devices. Hosts the SSE server to push real-time events to devices. Provides endpoints for properties, metrics, security events, and session management. Feeds data to AI engine for analysis. 

</details>

## ACC Features & Data flow

<details>
<summary>
System properties sync 
</summary>

**Sequence diagram:**

<img width="600" height="350" alt="mermaid-drawing (2)" src="https://github.com/user-attachments/assets/008bd15a-1c82-4f27-adca-8aafb49f43e6" />

**Description:**

ACC Worker Service collects device properties on every computer startup and sends them to TEMS API.

Properties collected:

Serial Number, MAC Addresses, UUID, Hostname
CPU (manufacturer, model, cores, architecture)
RAM (total capacity)
Storage (model, size, type)
GPU (model, VRAM)
OS (name, version, last boot time, last logged-in user)

**Acceptance criteria:**
1. Worker collects all specified system properties
2. Worker sends POST to /managed-assets/{id}/properties every 48 hours
3. On failure, worker logs the attempt to a log file

</details>

<details>
<summary>
Collect system metrics
</summary>

Copilot said: ### 2. Metrics Batch Sync **Description** ACC Worker
2. Metrics Batch Sync
**Description**

ACC Worker Service collects performance metrics every 10 seconds and stores them in memory. Every 30 minutes, the worker sends all raw samples (180 records) as a batch to TEMS API. Raw data is preserved to enable AI analysis of patterns, spikes, and anomalies.

Metrics collected:

CPU Load (%)
Memory Usage (GB used)
Disk Free Space (GB)
Network Throughput (bytes sent/received)
Battery Health (laptops: capacity %, cycle count)

**API Endpoint**
    POST /managed-assets/{id}/metrics

**Request Body**
```
{
  "batch_start": "2025-12-28T10:00:00Z",
  "batch_end": "2025-12-28T10:29:50Z",
  "samples": [
    {
      "timestamp": "2025-12-28T10:00:00Z",
      "cpu_load_percent":  45,
      "ram_used_gb": 8.1,
      "disk_free_gb": 120.5,
      "network_bytes_sent":  3500,
      "network_bytes_received": 8900,
      "battery_health_percent": 92,
      "battery_cycle_count": 245
    },
    {
      "timestamp": "2025-12-28T10:00:10Z",
      "cpu_load_percent":  47,
      "ram_used_gb": 8.2,
      "disk_free_gb": 120.4,
      "network_bytes_sent":  4100,
      "network_bytes_received": 9200,
      "battery_health_percent": 92,
      "battery_cycle_count": 245
    }
  ]
}
```

**Sequence diagram**
<img width="600" height="455" alt="image" src="https://github.com/user-attachments/assets/e799bf03-15a0-43cb-892c-d08820116de6" />

**Acceptance Criteria:**
1. Worker samples metrics every 10 seconds and stores in memory
2. Worker sends all raw samples to API every 30 minutes
3. On success, worker clears in-memory samples
4. On failure, worker logs the attempt to a log file

</details>

## Communication (to be deleted)
### Outbound (ACC → TEMS)
Sync Type | Endpoint | Frequency | Description
-- | -- | -- | --
System Properties | POST /managed-assets/{id}/properties | On startup | Hardware specs, OS version, installed software, network configuration.
Metrics Batch | POST /managed-assets/{id}/metrics | Every 1 hour | Aggregated CPU, RAM, disk, and network metrics.
Security Events | POST /managed-assets/{id}/security | Immediate | Security alerts and AV status changes. Queued locally if offline.


### Inbound (TEMS → ACC via Polling)
Sync Type | Method | Latency | Description
-- | -- | -- | --
Notifications | SSE push | Instant | Warnings and recommendations.
Configuration | SSE push | Instant | Pushed when configuration changes.
Remote Session Requests | SSE push | Instant | User sees consent dialog immediately.
Critical Alerts | SSE push | Instant | Urgent security warnings.




