# Topic 7: Working with Webhooks and Event-Driven APIs (Step-by-Step Practical Blueprint)

**Course:** n8n Full-Stack Enterprise Automation Engineering  
**Module:** Event-Driven Architecture, Public Tunneling & Webhook Security  
**Author / Lead Engineer:** Abhishek Nikam (`abhishek.n@tayanasolutions.com`)  
**Target Repository:** `https://github.com/abhisheknikam3/topic-07-working-with-webhooks-and-event-driven-apis`  
**Primary Workflow File:** `Topic_07_Working_With_Webhooks_and_Event_Driven_APIs.json`  

---

## 1. Executive Summary & Objective

Unlike polling-based workflows that repeatedly ask external APIs for updates, **event-driven architectures** use webhooks to push real-time events the instant they occur. When building production webhook pipelines, engineers must master:
1. **Public HTTPS Tunneling (`ngrok`)**: Safely exposing a local self-hosted n8n instance (`localhost:5678`) to receive external callback payloads over TLS.
2. **Webhook Trigger Configuration**: Establishing `POST` endpoints with deterministic paths (`receive-leads`) and immediate `HTTP 200 OK` acknowledgments (`responseMode: onReceived`).
3. **Test vs. Production Webhook Routing**: Understanding the distinction between ephemeral `/webhook-test/` listeners for interactive debugging and persistent `/webhook/` endpoints for background production execution.
4. **Header & HMAC Signature Verification**: Securing public webhook URLs against payload spoofing using `Header Auth` (`X-Webhook-Signature`) and downstream `If` conditional signature checks.
5. **Lead Payload Normalization**: Capturing and structuring inbound JSON lead records (`leadId`, `name`, `email`) into clean downstream schemas.

This project delivers a complete, verified implementation of **Topic 7: Working with Webhooks and Event-Driven APIs**, complete with pre-pinned execution test data for immediate offline inspection.

---

## 2. System Architecture & Topology

### 2.1 Visual Pipeline Topology

```
┌─────────────────────────────────┐
│     External Client / Postman   │
│  POST /webhook/receive-leads    │
│  Header: X-Webhook-Signature    │
└────────────────┬────────────────┘
                 │ (HTTPS via ngrok Tunnel)
                 ▼
┌─────────────────────────────────┐
│         Webhook Trigger         │  (POST /receive-leads)
│  - Auth: Header Auth            │  - Response Mode: Immediately (200 OK)
│  - Captures Headers & Body      │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│    Verify Webhook Signature     │  (If Node)
│  - Checks x-webhook-signature   │  - == "my_shared_signing_secret_9988"
└────────────────┬────────────────┘
                 │
        ┌────────┴────────┐
        ▼ (True: Valid)   ▼ (False: Invalid)
┌───────────────────┐   ┌───────────────────────────┐
│ Process Lead      │   │ Reject Unauthorized       │
│ Metadata (Set)    │   │ (No-Op)                   │
│ - leadId: L-5544  │   └───────────────────────────┘
│ - leadName: David │
│ - leadEmail       │
└───────────────────┘
```

### 2.2 Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Client as External App / Postman
    participant Ngrok as ngrok HTTPS Tunnel
    participant Webhook as n8n Webhook Trigger
    participant Verify as Verify Webhook Signature (If)
    participant SetNode as Process Lead Metadata (Set)

    Client->>Ngrok: POST https://a1b2-34-56-78.ngrok-free.app/webhook/receive-leads
    Ngrok->>Webhook: Forward POST + X-Webhook-Signature + JSON Body
    Webhook-->>Client: HTTP 200 OK (Response Mode: Immediately)
    Webhook->>Verify: Evaluate headers['x-webhook-signature']
    alt Signature Valid
        Verify->>SetNode: Route True -> Extract leadId, name, email
        SetNode-->>SetNode: Emit LEAD_CAPTURED_AND_VERIFIED
    else Signature Invalid
        Verify-->>Verify: Route False -> Reject Unauthorized (No-Op)
    end
```

---

## 3. Step-by-Step Implementation Guide

### Step 1: Expose Your Local n8n Server using ngrok
To receive callbacks from external SaaS platforms, expose port `5678` over a public HTTPS tunnel:
1. Ensure your local n8n instance is running on port `5678`.
2. Open a terminal and start the ngrok tunnel:
   ```bash
   ngrok http 5678
   ```
3. Copy the generated HTTPS forwarding URL (e.g., `https://a1b2-34-56-78.ngrok-free.app`).
4. Register the tunnel domain as n8n's base `WEBHOOK_URL` and start n8n:
   ```bash
   export WEBHOOK_URL=https://a1b2-34-56-78.ngrok-free.app
   n8n start
   ```

---

### Step 2: Add and Configure the Webhook Trigger Node
1. Create a new workflow canvas and add a **Webhook** trigger node (`Webhook Trigger`).
2. Configure parameters:
   - **HTTP Method:** `POST`
   - **Path:** `receive-leads`
   - **Response Mode:** `Immediately` (`onReceived` — returns `HTTP 200 OK` immediately upon receipt)
3. Inspect the two generated routes:
   - **Test URL:** `https://<domain>/webhook-test/receive-leads` (active only while listening in the editor)
   - **Production URL:** `https://<domain>/webhook/receive-leads` (active continuously once the workflow is toggled Active)

---

### Step 3: Trigger a Test Webhook from Postman
1. Click **Listen for test event** in the n8n Webhook node.
2. In Postman, create a `POST` request to the **Test URL**:
   - **Header:** `Content-Type: application/json`
   - **Body (raw JSON):**
```json
{
  "leadId": "L-5544",
  "name": "David Brown",
  "email": "david@example.com"
}
```
3. Click **Send**. n8n immediately captures the `headers`, `query`, and `body` objects in the execution output panel.

---

### Step 4: Implement Webhook Signature Verification
To prevent unauthorized third parties from spoofing requests:
1. In the **Webhook Trigger** node, set **Authentication** to `Header Auth`:
   - **Name:** `X-Webhook-Signature`
   - **Value:** `my_shared_signing_secret_9988`
2. Add a downstream **If** node named **`Verify Webhook Signature`** to explicitly validate:
   - `{{ $json.headers['x-webhook-signature'] }}` equals `my_shared_signing_secret_9988` (or compare computed SHA-256 HMAC digests in production).
3. Route valid signatures to **`Process Lead Metadata`** and invalid requests to **`Reject Unauthorized (No-Op)`**.

---

### Step 5: Activate and Test the Production Webhook
1. Connect the **True** branch of `Verify Webhook Signature` to an **Edit Fields (Set)** node named **`Process Lead Metadata`**, mapping:
   - `leadId`: `{{ $json.body.leadId }}`
   - `leadName`: `{{ $json.body.name }}`
   - `leadEmail`: `{{ $json.body.email }}`
   - `signatureVerified`: `true`
   - `receivedAt`: `{{ $now.toISOString() }}`
   - `status`: `"LEAD_CAPTURED_AND_VERIFIED"`
2. Rename the workflow to **`N8N Lead Webhook Workflow`**, click **Save**, and toggle the workflow status to **Active**.
3. Send the Postman `POST` request (including `X-Webhook-Signature: my_shared_signing_secret_9988`) to the **Production URL**.
4. Postman receives `200 OK` immediately, and the background execution log appears under n8n **Executions**.

---

## 4. Test vs. Production Webhook Comparison Matrix

| Feature | Test Webhook (`/webhook-test/...`) | Production Webhook (`/webhook/...`) |
| :--- | :--- | :--- |
| **Activation Requirement** | Workflow can remain `Inactive` | Workflow must be toggled `Active` |
| **Listener Lifespan** | Single-shot (listens for 120s or 1 event) | Persistent (runs continuously 24/7) |
| **UI Behavior** | Displays live data directly on canvas nodes | Logs runs silently in the **Executions** tab |
| **Primary Use Case** | Interactive development & payload inspection | Live external integrations & SaaS callbacks |

---

## 5. Verification & Test Telemetry

The workflow JSON (`Topic_07_Working_With_Webhooks_and_Event_Driven_APIs.json`) includes complete **pre-pinned test data** (`pinData`) for offline inspection.

### Verified Output (`Process Lead Metadata`):
```json
{
  "leadId": "L-5544",
  "leadName": "David Brown",
  "leadEmail": "david@example.com",
  "signatureVerified": true,
  "receivedAt": "2026-11-27T09:59:38.000Z",
  "status": "LEAD_CAPTURED_AND_VERIFIED"
}
```

---

## 6. LMS Assessor Submission Details

- **Student Name:** Abhishek Nikam
- **Email:** `abhishek.n@tayanasolutions.com`
- **Course Module:** Topic 7: Working with Webhooks and Event-Driven APIs
- **GitHub Repository:** `https://github.com/abhisheknikam3/topic-07-working-with-webhooks-and-event-driven-apis`
- **Workflow JSON File:** `Topic_07_Working_With_Webhooks_and_Event_Driven_APIs.json`
- **Documentation Guide:** `README.md` & `README.pdf`
