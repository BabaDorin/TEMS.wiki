## Context
Tems Agent Client Collector (Tems ACC) is a suite of two client (also referred to as edge) applications, installed on each remote-manageable computer:
- A background service for collecting and analysing system parameters
- A desktop application with user-friendly UI for interracting with ACC, Remote Desktop or TEMS system.

## High Level Diagram


## Data flow
<details>
<summary> Click to view diagram </summary>
<img width="1385" height="4181" alt="image" src="https://github.com/user-attachments/assets/eafb2cf3-f9d5-4e66-8d71-40b92f3eafe0" />
</details>

## Communication: ACC <-> TEMS

### Outbound (ACC → TEMS)
Sync Type | Endpoint | Frequency | Description
-- | -- | -- | --
System Properties | POST /managed-assets/{id}/properties | Every 48 hours | Hardware specs, OS version, installed software, network configuration.
Metrics Batch | POST /managed-assets/{id}/metrics | Every 1 hour | Aggregated CPU, RAM, disk, and network metrics.
Security Events | POST /managed-assets/{id}/security | Immediate | Security alerts and AV status changes. Queued locally if offline.


### Inbound (TEMS → ACC via Polling)
Sync Type | Endpoint | Frequency | Description
-- | -- | -- | --
Notifications | GET /managed-assets/{id}/inbox | Every 30 seconds | Retrieves pending warnings, recommendations, and session requests.
Remote Session Requests | Included in /inbox | Every 30 seconds | If pending, user sees consent dialog. Upon approval, WebRTC signaling begins.
Configuration | GET /managed-assets/{id}/config | On startup + on change | Fetches agent configuration when server version changes.




