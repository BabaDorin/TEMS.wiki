Links:
- [Market analysis done by Gemini](https://gemini.google.com/share/70f35cc22992)

# TEMS ticket strategy
Key ideas:
- Ticket management should be one of the things that will make TEMS stand out
- TEMS should be ITIL v3 and ITIL v4 compatible
- Move from hardcoded forms to more user-friendly communication focused approach, including letting users open tickets via teams or slack chat, or via TEMS Ui but allowing the user to tell directly what he wants, and the AI underneath will extract necessary info and ask the user for missing input data, based on what the user is requesting;
- Configurable agentic AI automation for solving some of the tickets, such as: automatically assigning a licence to someone (with or vitout agent's approval). Agentic AI flows will be configured by TEMS administrators.
- Ticket categories:
   - Incident: An unplanned interruption or reduction in quality of a service. Something is broken;
   - Security Incident: A confirmed or suspected breach of security policy (e.g., Phishing attempt, Malware);
   - Service request: A formal request from a user for something to be provided (e.g., access, hardware, information). "I want something.";
   - Problem: The underlying cause of one or more Incidents. Incidents are the symptoms; Problems are the disease;
   - Change request: The addition, modification, or removal of anything that could have an effect on IT services;
   - Alert / Event: A machine-generated notification (from AWS CloudWatch, Datadog, Zabbix);
- Tickets will acts as a communication channel as they'll have a chat between user/users and agent/agents. Communication will be like an interface. It will take place regardless of the channel. E.g: Agent will respond in tems, but user will see the response in teams or slack and vice versa.

### More on ticket categories
Each client will have the freedom to determine fields required for each ticket type, their states and so on.
Idea for first iteration: Have pre-defined steps with logic already coded, but let the user select which states he wants to keep and which ones to exclude (The client will see an ordered chain of steps and only select those that apply).

# Implementation

Ticket document:
```
- Ticket ID : guid
- Tenant ID : guid
- Ticket Human Readable ID : string, e.g.: INC-001
- Type : TicketType
```

Ticket type document
```
- Type ID : guid
- Tenant ID : guid
- Name : string, e.g.: Incident
- Description : string
- States : ordered list of Ticket State
- Attributes: ordered list (by priority) of Ticket Property
```

Ticket state document
```
TBD
```

Ticket Property document
```
TBD
```
 