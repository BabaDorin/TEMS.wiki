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

Ticket type document
```
{
  "_id": "guid",
  "tenant_id": "guid",
  "name": "string", // e.g. "Security Incident"
  "description": "string",
  "itil_category": "enum", // INCIDENT, PROBLEM, CHANGE, REQUEST
  "workflow_config": {
    "states": [
      {
        "id": "string", // "analyzing"
        "label": "Analyzing",
        "type": "enum", // OPEN, WIP, PENDING, RESOLVED, CLOSED
        "allowed_transitions": ["remediated", "false_positive"],
        "automation_hook": "guid_agent_flow" // Optional: ID of AI Agent flow to trigger on entry
      }
    ],
    "initial_state_id": "string"
  },
  "attribute_definitions": [
    {
      "key": "string", // "affected_asset_id"
      "label": "string", // "Affected Asset"
      "data_type": "enum", // STRING, NUMBER, BOOL, DATE, USER, ASSET_REF
      "is_required": "boolean",
      "ai_extraction_hint": "string", // Prompt context: "Extract the server name or IP mentioned"
      "validation_rule": "regex_string" // Optional
    }
  ]
}
```

Ticket instance document:
```
{
  "_id": "guid",
  "tenant_id": "guid",
  "ticket_type_id": "guid", // Reference to Ticket Type
  "human_readable_id": "string", // INC-1024
  "summary": "string", // Calculated by AI or User input
  "current_state_id": "string",
  "priority": "enum", // LOW, MEDIUM, HIGH, CRITICAL (ITIL standard)
  "reporter": {
    "user_id": "guid",
    "channel_source": "enum", // TEAMS, SLACK, WEB
    "channel_thread_id": "string" // For bi-directional sync
  },
  "assignee_id": "guid", // Nullable
  // Dynamic fields stored in key-value pairs for indexing efficiency
  "attributes": {
    "affected_asset_id": "srv-01",
    "severity_score": 5
  },
  "audit_metadata": {
    "created_at": "ISODate",
    "updated_at": "ISODate",
    "resolved_at": "ISODate"
  }
}
```

Ticket conversation document
```
{
  "_id": "guid",
  "ticket_id": "guid",
  "messages": [
    {
      "sender_type": "enum", // USER, AGENT, AI_SYSTEM
      "sender_id": "guid",
      "timestamp": "ISODate",
      "content": "string", // "My laptop is smoking."
      "channel_message_id": "string", // External ID for Teams/Slack sync
      "is_internal_note": "boolean"
    }
  ]
}
```