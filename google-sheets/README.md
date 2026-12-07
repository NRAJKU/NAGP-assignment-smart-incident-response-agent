# Google Sheets Data Sources

This project uses one Google Spreadsheet with two tabs as reference data
for the ShopNow Smart Incident Response Agent.

## Spreadsheet

-   **Spreadsheet ID:** `1ZtAsQl0paCOmO_bci5WrkesXP6SQc7DtrAhuAT_6AYc`
-   **Tabs used:** `Team Directory`, `Incident History`
-   **Access:** n8n reads the spreadsheet through the configured Google
    Sheets OAuth credential. Credential values are not stored in this
    documentation.

## 1. Team Directory

The AI Agent uses this tab to identify the responsible team and retrieve
its on-call contact and escalation channel. The workflow also reads this
tab independently to validate the team's exact name and contact details.

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `team`                              Exact team name; the agent's
                                      `responsible_team` must match this
                                      value.

  `owns`                              Services and business capabilities
                                      owned by the team.

  `typical_symptoms_reported`         Symptoms commonly associated with
                                      the team's area of responsibility.

  `on_call_contact`                   Team on-call contact.

  `escalation_channel`                Team escalation channel.
  -----------------------------------------------------------------------

### Current records

  -------------------------------------------------------------------------------------------------------------------
  team           owns              typical_symptoms_reported   on_call_contact                   escalation_channel
  -------------- ----------------- --------------------------- --------------------------------- --------------------
  Payments       Payment           Checkout fails at payment   payments-oncall@shopnow.example   #payments-oncall
  backend        processing,       step; card payments                                           
                 checkout, refunds declined; customers charged                                   
                                   twice; refund not received;                                   
                                   order stuck at payment                                        

  Catalog and    Product listings, Search returns nothing or   catalog-oncall@shopnow.example    #catalog-search
  search         search,           wrong results; products                                       
                 recommendations   missing or showing wrong                                      
                                   price or image;                                               
                                   recommendations look broken                                   
  -------------------------------------------------------------------------------------------------------------------

## 2. Incident History

The AI Agent uses this tab when current symptoms plausibly match a known
incident. It should skip the history lookup for clearly unrelated
symptoms, such as a product-search issue with no checkout or payment
symptoms. If a match is used, the response must cite the actual incident
ID and resolving team. If no relevant match exists or the lookup is
skipped, the response must not invent an incident reference.

The workflow independently reads this tab to validate any historical
incident reference and associated details returned by the agent.

  Column                Description
  --------------------- -----------------------------------------------
  `incident_id`         Unique historical incident identifier.
  `symptoms_reported`   Symptoms observed in the historical incident.
  `resolving_team`      Team that resolved the historical incident.
  `root_cause`          Recorded cause of the incident.
  `resolution`          Recorded corrective action or resolution.

### Current records

  ----------------------------------------------------------------------------------
  incident_id    symptoms_reported   resolving_team   root_cause      resolution
  -------------- ------------------- ---------------- --------------- --------------
  INC-101        Checkout failing at Payments backend Payment         Rolled back
                 payment step;                        configuration   the latest
                 customers see                        deployed with a payment
                 Something went                       wrong setting   release
                 wrong                                                

  INC-087        Customers charged   Payments backend Duplicate       Fixed
                 twice for one order                  payment         duplicate
                                                      requests after  request
                                                      a timeout       handling and
                                                                      refunded
                                                                      affected
                                                                      customers
  ----------------------------------------------------------------------------------

## Workflow usage

The spreadsheet is accessed in two distinct ways:

1.  **AI Agent tools:** The agent can query the Team Directory and, when
    symptom similarity warrants it, the Incident History tab during
    reasoning.
2.  **Independent validation reads:** Separate Google Sheets nodes read
    both tabs after the agent responds. The validation code uses these
    records to verify the exact team/contact/channel and any historical
    incident reference.

These access paths are intentional: agent tool calls support
context-aware reasoning, while independent reads support deterministic
output validation.

## Maintenance notes

-   Keep the column names unchanged unless the corresponding n8n Google
    Sheets nodes and validation code are updated.
-   Use exact team names consistently in `Team Directory` and
    `Incident History`.
-   Add historical incidents only when their IDs, symptoms, resolving
    teams, root causes, and resolutions are supported by incident
    records.
-   Do not place OAuth tokens, API keys, passwords, or other credentials
    in this file or in the Git repository.
