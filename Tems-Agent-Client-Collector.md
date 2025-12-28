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

## Components
### ACC Background Service
A cross-platform . NET Worker Service that runs with elevated privileges. Collects system data (properties, metrics, security events) and sends it to TEMS API via HTTPS. Maintains an SSE connection to receive real-time updates from TEMS. Communicates with ACC UI via IPC.

Technology stack:
Purpose | Tool
-- | --
Framework | .NET 8 Worker Service
Scheduling | Quartz.NET
HTTP Client | HttpClient (built-in)
Local Storage | SQLite
IPC | Named Pipes (Windows) / Unix Sockets (macOS, Linux)

### ACC UI
A cross-platform desktop application that runs in the system tray. Displays notifications, warnings, and recommendations to the user. Shows remote session consent dialogs. Receives data from ACC Background Service via IPC.

Technology stack:
Purpose | Tool
-- | --
Framework | Avalonia UI
Pattern | MVVM (CommunityToolkit.Mvvm)
System Tray | Avalonia. Desktop (built-in)
IPC | Named Pipes (Windows) / Unix Sockets (macOS, Linux)

### TEMS API

The cloud backend that receives and stores data from all managed devices. Hosts the SSE server to push real-time events to devices. Provides endpoints for properties, metrics, security events, and session management. Feeds data to AI engine for analysis.

## Data flow
<details>
<summary> Click to view diagram </summary>
<img width="1385" height="4181" alt="image" src="https://github.com/user-attachments/assets/eafb2cf3-f9d5-4e66-8d71-40b92f3eafe0" />
</details>

## ACC Features

<details>
<summary>
System properties sync 
</summary>

System properties are collected by the 

</details>

### System Properties Sync

### Outbound (ACC → TEMS)
Sync Type | Endpoint | Frequency | Description
-- | -- | -- | --
System Properties | POST /managed-assets/{id}/properties | Every 48 hours | Hardware specs, OS version, installed software, network configuration.
Metrics Batch | POST /managed-assets/{id}/metrics | Every 1 hour | Aggregated CPU, RAM, disk, and network metrics.
Security Events | POST /managed-assets/{id}/security | Immediate | Security alerts and AV status changes. Queued locally if offline.


### Inbound (TEMS → ACC via Polling)
Sync Type | Method | Latency | Description
-- | -- | -- | --
Notifications | SSE push | Instant | Warnings and recommendations.
Configuration | SSE push | Instant | Pushed when configuration changes.
Remote Session Requests | SSE push | Instant | User sees consent dialog immediately.
Critical Alerts | SSE push | Instant | Urgent security warnings.




