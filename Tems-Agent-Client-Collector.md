## Context
Tems Agent Client Collector (Tems ACC) is a suite of two client (also referred to as edge) applications, installed on each remote-manageable computer:
- A background service for collecting and analysing system parameters
- A desktop application with user-friendly UI for interracting with ACC, Remote Desktop or TEMS system.

## High Level Diagram
<img width="500" height="300" alt="mermaid-drawing" src="https://github.com/user-attachments/assets/a2188c24-4e73-4443-aeb6-3692375aba48" />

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
Collect system properties & ping on startup
</summary>

**Description:**

ACC Worker Service collects device properties on every computer startup and sends them to TEMS API.

Properties collected:

Serial Number, MAC Addresses, UUID, Hostname
CPU (manufacturer, model, cores, architecture)
RAM (total capacity)
Storage (model, size, type)
GPU (model, VRAM)
OS (name, version, last boot time, last logged-in user)

**Sequence diagram:**

<img width="600" height="350" alt="mermaid-drawing (2)" src="https://github.com/user-attachments/assets/008bd15a-1c82-4f27-adca-8aafb49f43e6" />

**Acceptance criteria:**
1. Worker collects all specified system properties
2. Worker sends POST to /managed-assets/{id}/properties every 48 hours
3. On failure, worker logs the attempt to a log file

</details>

<details>
<summary>
Collect system metrics
</summary>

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

<details>
<summary>
Collect security events
</summary>

**Description**

ACC Worker Service monitors the device for security-related events and sends them to TEMS API immediately when detected. Some events are detected in real-time via OS events, others are checked periodically (every 5 minutes).

**Events monitored:**

Event | Detection Method | Windows | Linux | macOS
-- | -- | -- | -- | --
USB device connected | Real-time OS event | WMI Win32_USBHub | udev events | system_profiler SPUSBDataType
Failed login attempts | Poll OS logs every 5 min | Event Log ID 4625 | /var/log/auth.log | /var/log/system.log
Firewall status changed | Poll every 5 min | netsh advfirewall show allprofiles | ufw status | pfctl -s info
Disk encryption status | Poll every 5 min | manage-bde -status (BitLocker) | lsblk + LUKS check | fdesetup status (FileVault)
Pending OS updates | Poll every 5 min | Windows Update API | apt list --upgradable | softwareupdate -l

**API Endpoint**

POST /managed-assets/{id}/security-events

**Request body**
`{`
  `"timestamp": "2025-12-28T14:32:15Z",`
  `"event_type": "usb_device_connected",`
  `"severity": "medium",`
  `"details": {`
    `"device_name": "SanDisk Ultra USB 3.0",`
    `"device_id": "VID_0781&PID_5581"`
  `}`
`}`

**Event types**
-- | -- | --
usb_device_connected | medium | device_name, device_id
failed_login_attempt | high | username, attempt_count, time_window
firewall_disabled | high | previous_state, new_state
disk_encryption_disabled | high | drive, encryption_method
pending_os_updates | low | update_count, critical_count

**Sequence diagram**

<img width="600" height="450" alt="image" src="https://github.com/user-attachments/assets/e8d7addd-80b1-4abe-aec8-597b1417581c" />

**Acceptance Criteria**
1. Worker detects USB device connections in real-time
2. Worker polls OS logs for failed login attempts every 5 minutes
3. Worker polls firewall status every 5 minutes
4. Worker polls disk encryption status every 5 minutes
5. Worker polls pending OS updates every 5 minutes
6. Worker sends POST to API immediately when event is detected
7. On failure, worker logs the attempt to a log file

</details>

<details>
<summary>DRAFT: Notifications</summary>

**Description**

ACC Worker Service maintains a persistent SSE (Server-Sent Events) connection to TEMS API. When TEMS sends a notification, the worker receives it and forwards to ACC UI via IPC for display to the user.

**Notification types:**

Informational messages from IT support
Warnings (e.g., "Your antivirus is outdated")
Recommendations (e.g., "Restart to apply updates")
Announcements (e.g., "Scheduled maintenance tonight")

SSE Endpoint

GET /managed-assets/{id}/events

Event Stream

```
event:  notification
data: {"id": "n-123", "type":  "warning", "title": "Antivirus Outdated", "message": "Your antivirus definitions are 7 days old.  Please update.", "created_at": "2025-12-28T14:32:15Z"}

event: notification
data: {"id": "n-124", "type": "info", "title":  "Scheduled Maintenance", "message": "System maintenance tonight at 10 PM. Save your work.", "created_at": "2025-12-28T15:00:00Z"}
```

type | Icon | Behavior
-- | -- | --
info | ℹ️ | Standard popup, auto-dismiss after 10s
warning | ⚠️ | Persistent popup, requires dismiss
error | ❌ | Persistent popup, requires dismiss
success | ✅ | Standard popup, auto-dismiss after 5s

**Sequence diagram**

<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/6342f9c1-a861-41aa-adca-dc9d9d86591e" />

**Acceptance Criteria**
1. Worker maintains persistent SSE connection to TEMS API
2. Worker receives notification events from SSE stream
3. Worker forwards notification to ACC UI via IPC
4. ACC UI displays notification to user (system tray popup)
5. On SSE disconnect, worker reconnects automatically

</details>

<details>
<summary>
Remote desktop I Core Logic
</summary>
**Description**

IT Support technician initiates a remote session from TEMS Web Portal. ACC displays a consent dialog to the user. If accepted, the technician can view and control the user's desktop in real-time.

**Technology Stack:**

Signaling: TEMS API (extend existing)
Media Relay: coturn (open-source, BSD 3-Clause)
ACC WebRTC: SIPSorcery library
Browser: Native WebRTC API

**Sequence diagram**

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/79a90f28-8899-4123-b7fb-86da98b62358" />


**Acceptance Criteria**

1. Technician can request remote session from TEMS Web Portal
2. ACC displays consent dialog with technician name and reason
3. User can accept or decline (auto-decline after 60 seconds)
4. On accept, technician sees user's screen in browser
5. Technician can control mouse and keyboard remotely
6. Either party can end the session at any time
</details>

<details>
<summary>
Remote Desktop II Security Layer
</summary>
**Description**

All remote session requests must be cryptographically verified to ensure only legitimate TEMS technicians can request access. ACC must verify the request origin, technician identity, and prevent replay attacks before showing the consent dialog.

**Security requirements**

Layer | Implementation
-- | --
Request Signing | Session request includes JWT signed by TEMS
Technician Identity | JWT contains verified technician ID, name, email
Tenant Binding | JWT contains tenant_id - ACC rejects requests for other tenants
Time-bound | JWT expires in 60 seconds
Replay Protection | JWT contains unique nonce - ACC rejects reused nonces
Transport | TLS 1.3 for signaling, DTLS for media
TURN Auth | Per-session credentials, time-limited

**Session request JWT**
```
{
  "jti": "sess-456",
  "iat": 1735395135,
  "exp": 1735395195,
  "nonce": "a1b2c3d4e5f6",
  "tenant_id": "tenant-789",
  "device_id": "device-123",
  "technician":  {
    "id":  "tech-001",
    "name": "John Smith",
    "email": "john. smith@company.com"
  },
  "reason": "Troubleshoot printer issue",
  "turn":  {
    "urls": ["turn: turn.tems.example.com:3478"],
    "username": "1735395135:device-123",
    "credential": "hmac-generated-credential"
  }
}
```

**Sequence diagram**

<img width="600" height="550" alt="image" src="https://github.com/user-attachments/assets/709f8677-4625-4c63-a706-05ecbd353bbc" />

**Acceptance criteria**
1. TEMS API signs session request with private key (ES256)
2. ACC verifies JWT signature using embedded TEMS public key
3. ACC verifies tenant_id and device_id match
4. ACC verifies token not expired
5. ACC rejects already-seen nonces (replay protection)
6. ACC only shows consent dialog after all verifications pass
7. TURN credentials are generated per-session and expire after 5 minutes
8. All connections use TLS 1.3 / DTLS

</details>

<details>
<summary>DRAFT - Remote commands </summary>

Description

IT Support technician can execute predefined commands on the user's device from TEMS Web Portal without requiring a full remote desktop session. ACC receives the command via SSE and executes it locally.


Command | Description
-- | --
restart | Restart the device
shutdown | Shut down the device
lock_screen | Lock the screen
flush_dns | Clear DNS cache
clear_temp | Delete temporary files
sync_time | Sync system clock with NTP server
run_diagnostics | Run system diagnostics and return results

</details>

<details>
<summary>
DRAFT - Software inventory
</summary>
Description

ACC collects a list of installed software on the device and sends it to TEMS API. The inventory is collected on startup and then daily. This enables IT to track software across managed assets.
</details>

<details>
<summary>
DRAFT - export logs
</summary>

ACC collects system logs from the device and sends them to TEMS API on demand. When requested by a technician, ACC gathers relevant logs and uploads them for troubleshooting.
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




