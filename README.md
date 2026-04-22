# AI SOC Analyst v2.0 — Autonomous Threat Detection & Response

An automated, event-driven Security Operations Center (SOC) pipeline built with **n8n**. This system ingests security logs, fuses multiple Threat Intelligence (CTI) feeds, leverages an **OpenAI-powered AI Agent** for autonomous severity classification, and executes mitigation strategies safeguarded by a custom **JavaScript Guardrail Enforcement Engine**.

## Key Features

* **Autonomous Threat Hunting:** Ingests webhooks and polls application logs in real-time.
* **Pattern Detection & Deduplication:** Custom algorithms track IP behavior over time to detect Brute Force, Port Scans, DDoS indicators, and Impossible Travel anomalies.
* **Threat Intelligence Fusion:** Simultaneously enriches IP data using APIs from **VirusTotal, AbuseIPDB, GreyNoise**, and **GeoIP**, computing a unified composite risk score.
* **AI Decision Engine:** Utilizes OpenAI (GPT-4o-mini via LangChain) to analyze the fused context, assign severity (Low, Medium, High, Critical), map to MITRE ATT&CK techniques, and recommend actions.
* **Safety Guardrails Engine:** A strict JavaScript evaluation layer that prevents AI hallucinations or false positives from causing service disruptions (e.g., prevents blocking whitelisted IPs, known scanners, or executing rate-limited blocks).
* **Automated Mitigation & Audit:** Automatically triggers firewall API blocks for critical threats, adds suspicious IPs to a 24-hour watchlist, and logs all incidents to a Google Sheets Compliance Audit Log.

## System Architecture

The pipeline consists of the following major stages:

1. **Ingestion & Normalization:** Standardizes varied log formats (JSON, Syslog, Webhook) into a unified schema.
2. **Deduplication & Pattern Detection:** Calculates a base Anomaly Score by analyzing recent event velocity and variety per IP.
3. **Threat Intel Aggregation:** Parallel HTTP requests to external CTI feeds.
4. **AI Agent Analysis:** Prompts the LLM with structured JSON context to output a deterministic severity and action plan.
5. **Guardrail Enforcement:** Overrides the AI's decision if it violates predefined safety constraints (e.g., low confidence score, RIOT IP, API rate limits).
6. **Severity Routing:** Switch node routes the workflow to generate specific Incident Reports based on Final Severity.
7. **Execution & Auditing:** Triggers downstream actions (Block IP, Watchlist) and persists a comprehensive compliance audit log.

## Tech Stack & Integrations

* **Workflow Orchestration:** [n8n](https://n8n.io/)
* **Languages:** JavaScript (Node.js for custom code nodes)
* **AI/LLM:** OpenAI API (`gpt-4o-mini`), LangChain
* **Threat Intelligence APIs:**
  * [VirusTotal](https://www.virustotal.com/) (Malware/Reputation)
  * [AbuseIPDB](https://www.abuseipdb.com/) (Crowdsourced IP abuse)
  * [GreyNoise](https://www.greynoise.io/) (Internet scanner noise / RIOT)
  * [ipapi](https://ipapi.co/) (Geolocation)
* **Data Storage/Audit:** Google Sheets API, REST Webhooks

## Setup & Installation

1. **Prerequisites:** * An active [n8n instance](https://docs.n8n.io/hosting/) (Self-hosted or Cloud).
   * API Keys for OpenAI, VirusTotal, AbuseIPDB, and GreyNoise.
2. **Import Workflow:**
   * Download the `workflow.json` file from this repository.
   * In your n8n dashboard, click **Import from File** and select the downloaded JSON.
3. **Configure Credentials:**
   * Open the imported workflow.
   * Double-click the HTTP Request nodes for the Threat Intel feeds and replace the placeholder API keys with your own via the n8n credentials manager.
   * Connect your Google Sheets account in the "Export to Google Sheets" node.
4. **Activate:** Toggle the workflow to **Active**.

## Guardrail Engine Logic

The custom Guardrail Engine is a critical component that ensures the AI cannot recklessly block traffic. It evaluates:

* **GR1 (Block Threshold):** Downgrades `BLOCK` actions to `ALERT` if the external composite threat score is too low.
* **GR2 (Critical Downgrade):** Demotes `Critical` severity to `High` if pattern anomaly scores don't match the severity.
* **GR3 (Low Confidence):** Escalates to human review if the AI's confidence score is < 50%.
* **GR4 & GR5 (Whitelist/RIOT):** Strictly prevents auto-blocking of known good actors or benign internet scanners.
* **GR6 (Rate Limiting):** Caps the number of automated blocks per hour to prevent self-inflicted Denial of Service.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
