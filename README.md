# HubSpot Student Onboarding with Multi-Platform Integration

## Overview

This workflow automates the entire student onboarding process across multiple platforms the moment a new contact is added to a specific HubSpot list. Instead of manually creating records in Airtable, sending school community invites, updating HubSpot deals, and setting up Intercom contacts, this automation handles it all in one pass. If anything fails along the way, the team gets an immediate Slack alert with error details so nothing falls through the cracks.

## How It Works

```
HubSpot List Trigger -> Get Contact Details -> Get Associated Deal -> Upsert to Airtable -> Invite to School Community -> Check Success -> Update HubSpot Deal -> Format Phone -> Create Intercom Contact -> Check Success -> Update Airtable Status -> Slack Notification
```

On failure at any step, the workflow branches to update Airtable with the error and sends a Slack alert to the internal sales channel.

### Workflow Diagram

```mermaid
flowchart TD
    A["HubSpot Trigger\nContact Added to List"] --> B["HubSpot\nGet Contact Details"]
    B --> C["HubSpot\nGet Associated Deal"]
    C --> D["Airtable\nUpsert Student Record"]
    D --> E["HTTP Request\nInvite to School Community"]
    E --> F{"Check School\nInvite Success"}
    F -- Success --> G["HubSpot\nUpdate Deal with Airtable ID"]
    F -- Failure --> H["Airtable\nUpdate Error Status"]
    H --> I["Slack\nSchool Error Alert"]
    G --> J["Airtable\nUpdate HubSpot Status"]
    J --> K["Code\nFormat Phone Number"]
    K --> L["Intercom\nCreate Contact"]
    L --> M{"Check Intercom\nSuccess"}
    M -- Success --> N["Airtable\nMark as Onboarded"]
    M -- Failure --> O["Airtable\nIntercom Error Status"]
    N --> P["Slack\nSuccess Message"]
    O --> Q["Slack\nIntercom Error Alert"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#2C5F7C,color:#fff
    style D fill:#3D5A80,color:#fff
    style E fill:#4A6D7C,color:#fff
    style F fill:#4A5568,color:#fff
    style G fill:#2C5F7C,color:#fff
    style H fill:#274C36,color:#fff
    style L fill:#3D5A80,color:#fff
    style M fill:#4A5568,color:#fff
    style N fill:#274C36,color:#fff
    style P fill:#274C36,color:#fff
```

### Workflow Steps

1. **HubSpot Trigger** - Fires when a contact is added to List 480 (property change on list memberships).
2. **Get Contact Details** - Retrieves the full contact record from HubSpot (name, email, etc.).
3. **Get Associated Deal** - Pulls the deal linked to this contact, including phone, city, state, zip, and program tier.
4. **Upsert to Airtable** - Creates or updates a student record in Airtable, matched by email, with all contact and deal fields.
5. **Invite to School Community** - Sends an HTTP POST to the school community API to invite the student by email.
6. **Check School Invite Success** - Verifies the invite returned a 200 or 201 status. On failure, updates Airtable with the error and sends a Slack alert.
7. **Update HubSpot Deal** - Writes the Airtable record ID back to a custom property on the HubSpot deal.
8. **Update Airtable Status** - Marks the Airtable record as "HubSpot Updated."
9. **Format Phone Number** - Strips non-digit characters from the phone number for Intercom compatibility.
10. **Create Intercom Contact** - Creates the student as a contact in Intercom with name, phone, email, and custom attributes (city, state, zip, program tier).
11. **Check Intercom Success** - Verifies the Intercom contact was created. On failure, updates Airtable and sends a Slack alert.
12. **Final Status Update** - Marks the Airtable record as "Onboarded - Awaiting Leads" and sends a Slack success message.

## Nodes

| Node | Type |
|------|------|
| Contact Added to List 480 | HubSpot Trigger |
| Get Contact Details | HubSpot (get contact) |
| Get Associated Deal | HubSpot (get all deals) |
| Upsert to Airtable | Airtable (upsert) |
| Invite to School Community | HTTP Request (POST) |
| Check School Invite Success | If |
| Update Airtable - School Error | Airtable (update) |
| Send Slack Alert - School Error | Slack (send message) |
| Update HubSpot Deal with Airtable ID | HubSpot (update deal) |
| Update Airtable - HubSpot Updated | Airtable (update) |
| Format Phone Number | JavaScript Code |
| Create Intercom Contact | Intercom (create contact) |
| Check Intercom Success | If |
| Update Airtable - Intercom Error | Airtable (update) |
| Send Slack Alert - Intercom Error | Slack (send message) |
| Update Airtable - Onboarded | Airtable (update) |
| Send Slack Success Message | Slack (send message) |

## Integrations

- **HubSpot** - Trigger source and deal/contact management
- **Airtable** - Central student record tracking and status management
- **Intercom** - Student support contact creation
- **Slack** - Real-time success and error notifications to the internal sales channel
- **HTTP Request** - School community platform invite API

## Setup

1. Import `HubSpot_Student_Onboarding_with_Multi_Platform_Integration.json` into your n8n instance.
2. Configure credentials for HubSpot, Airtable, Intercom, and Slack.
3. Update the Airtable Base ID and Table ID in the upsert and update nodes.
4. Set the School Community API endpoint URL and authorization token in the HTTP Request node.
5. Update the HubSpot custom property name for the Airtable ID field.
6. Verify the Slack channel name matches your workspace (default: #vp-internal-sales).
7. Activate the workflow.
