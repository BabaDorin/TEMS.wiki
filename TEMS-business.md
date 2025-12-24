# What is TEMS?

TEMS stands for "Technical Equipment Management System", but it goes beyond basic equipment management as it encapsulates all use-cases of an ITSM solution. Before first production or MVP release, a rename may be considered.

TEMS is a platform that brings together the following:

## Asset (inventory) management

TEMS clients are free to decide what they want to store. TEMS is being designed for "Technical eqipment" capabilities, but the logic and the interface is rather generic, which would allow the client to store whatever kind of items they want, as the structure of the data is dynamic and decided by system administrators.

To not overcomplicate things, from now on we'll assume only technical equipments, such as laptops, monitors, phones etc are stored and managed by the system.

Down below is the IT Asset lifestyle:

<img width="400" height="330" alt="image" src="https://github.com/user-attachments/assets/62cc69ef-1f90-4354-98f4-aee4ade2fe35" />

### Planning (The Strategic Phase)
Before an asset is ever bought, the organization must justify the need.

Business/Process: Managers perform a Needs Assessment and Cost-Benefit Analysis. They check if the request aligns with the current budget and the IT strategy (e.g., "Do we need more servers, or should we move to the Cloud?").

Technical: In the ITSM tool, this often starts as a Request for Change (RFC) or a Service Request. The system checks against the existing inventory to see if a spare asset can be repurposed instead of buying a new one.

### Procurement (Acquisition)
Once the plan is approved, the asset is sourced.

Business/Process: Procurement teams handle vendor selection, contract negotiation, and PO (Purchase Order) generation. They ensure the asset has a warranty and meets compliance standards.

Technical: The ITSM tool integrates with Financial/ERP systems. A "skeleton record" is created in the Asset Management module. This record holds the PO number, vendor info, and expected delivery date.

### Deployment (The "In-Use" Phase)
The asset arrives and is prepared for the end-user.

Business/Process: The asset is unboxed, inspected, and "Asset Tagged" (a physical sticker with a barcode). It is then assigned to a specific user or department for accountability.

Technical:

Configuration: Technicians install the OS and required software.

Discovery: Once the asset hits the network, Discovery Tools automatically detect it and populate the CMDB with technical details (CPU, RAM, MAC address).

<details>
<summary>How is discovery implemented in existing ITSM solutions</summary>
Technicians should focus on the physical (tagging) and the initial setup. The system then takes over the data entry for technical specifications (CPU, RAM, Disk space, etc.) through ServiceNow Discovery and the Identification and Reconciliation Engine (IRE).

Here is the technical breakdown of how this automation works and how it handles changes over time.

1. How ServiceNow Discovery Automates the CMDB
ServiceNow uses a four-phase process to ensure a device is not just "found," but deeply understood without a technician typing a single word.

Phase 1: Scanning (Shazzam): The system sends a "ping" to a range of IP addresses. It looks for open ports (like port 135 for Windows or 22 for Linux) to see if anything is there.

Phase 2: Classification: Once a device responds, ServiceNow asks: "What are you?" It uses Classifiers to identify if the device is a Dell laptop, a Cisco switch, or a Linux server.

Phase 3: Identification: This is the most critical part for you. The system checks the IRE. It looks at unique identifiers (like Serial Number or MAC Address).

Scenario: If your technician already created a "placeholder" record when they tagged the laptop, the IRE "matches" the live device to that record instead of creating a duplicate.

Phase 4: Exploration: Now, the system goes deep. It executes "Probes" or "Patterns" to pull the exact hardware specs: CPU model/speed, total RAM, Storage capacity, and OS version.

2. Handling Changes Automatically (The "Drift")
You mentioned adjusting values if they change over time (e.g., a technician adds more RAM). ServiceNow handles this through Scheduled Discovery.

The Update Mechanism: You can set Discovery to run every 24 hours (or more/less frequently).

Technical Logic: If a server originally had 16GB of RAM and is now discovered with 32GB, ServiceNow sees the discrepancy. Because the Serial Number matches the existing record, it simply overwrites the RAM value in the CMDB.

Audit Trail: The system doesn't just change the number; it logs the change in the History of that Configuration Item (CI). You can see exactly when the RAM was upgraded without anyone having to manually update the asset record.

To achieve this level of automation, you have two main technical paths:

Method | How it works | Best For...
-- | -- | --
Agentless (Standard) | Uses a "MID Server" on your network to remotely log into devices via WMI (Windows) or SSH (Linux). | Servers and stationary network gear.
Agent-Based (ACC) | A tiny piece of software (Agent Client Collector) is installed on the device itself. | Laptops and Remote Workers. This is perfect for your technicians because the agent can be part of their "standard image" installation.

4. The Technician's Ideal Workflow
Under this automated model, your technician's job is simplified to:

Unbox & Tag: Affix the physical barcode.

Scan: Use the ServiceNow Mobile App to scan the barcode and the serial number (this creates the initial record in seconds).

Image: Install the OS image which includes the ACC Agent.

Deploy: Hand it to the user.

Everything else—the CPU type, the exact RAM, the MAC address, and even the software installed—is populated by the system the moment the laptop connects to the internet.

</details>

Status Update: The asset status in the system changes from "Ordered" to "In Use."

### Maintenance & Support (The Longest Phase)
The asset is active, but it requires upkeep to remain valuable.

Business/Process: This involves Scheduled Maintenance and Incident Management. The goal is to maximize the asset's uptime and ensure it remains secure (patching).

Technical: * Ticketing: Every repair or help desk call is linked to that specific Asset ID. This allows the business to see if a specific laptop model is a "lemon" (failing too often).

Software Asset Management (SAM): The system tracks license usage to ensure the company isn't paying for software that isn't being used or violating legal agreements.

### Retirement & Disposal (The End of Life)
When the asset is no longer cost-effective or is technologically obsolete.

Business/Process: The organization decides to decommission the asset. This requires a Data Destruction policy (shredding hard drives or wiping data) and an environmentally friendly disposal method (recycling or reselling).

Technical: * De-provisioning: The asset is removed from the network, and software licenses are "reclaimed" (put back into the pool for others to use).

Final Update: The status is changed to "Retired" or "Disposed." The record is archived for audit purposes but removed from the "active" inventory to stop depreciation costs and maintenance alerts.

