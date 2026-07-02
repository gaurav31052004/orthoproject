# Task 03 - HubSpot & WhatsApp CRM Integration Design

This document details the end-to-end integration architecture to connect the OrthoNow landing page to HubSpot CRM, Karix WhatsApp API, and Google Ads.

---

## 1. End-to-End Architecture Flow

```mermaid
graph TD
    A[index.html Form Submit] -->|1. AJAX POST with gclid & metadata| B(Serverless API Route /api/leads)
    
    B -->|2. Search Contact by Phone| C{HubSpot Search API}
    
    C -->|Match Found| D[Update Contact + Add Audit Note]
    C -->|No Match| E[Create New Contact]
    
    D & E -->|3. Trigger WhatsApp Template| F[Karix WhatsApp API]
    D & E -->|4. Push Offline Conversion| G[Google Ads Offline Conversion API]
    
    F -->|Callback / Status Webhook| H[Karix Webhook Listener]
    H -->|Sync Delivery Status| I[Update CRM Contact Timeline]
```

### Technology Selection: Direct API Call (via Serverless API Route)
We will use a **custom serverless function** (e.g., Vercel Functions or AWS Lambda) acting as a secure middleware layer. 
* **Why not HubSpot Forms API / Native Embed?** HubSpot’s native form embed and standard Forms API **only deduplicate contacts by Email**. Since our landing page is a minimal, high-conversion 2-field form (Name + Phone) with *no email field*, HubSpot's default handler would create a duplicate contact for every single form submission, cluttering the CRM database.
* **Why not Zapier/Make?** While faster to set up, standard visual automation builders introduce unnecessary execution latency (often 1–5 minutes depending on plan levels), which violates our 2-minute WhatsApp SLA. They also lack the granular control required to handle complex phone deduplication logic.

---

## 2. Resolving the HubSpot Phone Deduplication Trap

Because HubSpot does not deduplicate on phone numbers out-of-the-box, our custom backend middleware will handle deduplication programmatically:

1. **Step 1: Lookup Contact by Phone:**  
   The middleware queries the HubSpot CRM Search API:
   ```http
   POST https://api.hubapi.com/crm/v3/objects/contacts/search
   Authorization: Bearer YOUR_ACCESS_TOKEN
   Content-Type: application/json
   ```
   **Payload:**
   ```json
   {
     "filterGroups": [
       {
         "filters": [
           {
             "propertyName": "phone",
             "operator": "EQ",
             "value": "9876543210"
           }
         ]
       }
     ]
   }
   ```
2. **Step 2: Conditional Logic (The Shared Phone Number Trap):**
   * **If no contact is found:** Create a new contact via `POST /crm/v3/objects/contacts` setting Name, Phone, Clinic Preference, Source (`Google Ads - Consultation Landing Page`), and Lead Status (`New Enquiry`).
   * **If a contact is found:** 
     * **Indian Context Trap:** In Indian healthcare, it is highly common for family members (e.g., children booking for parents) to submit different names using the same phone number. 
     * **Handling different names:** If the name on the new submission differs significantly from the existing name in HubSpot, we **do not** overwrite the contact name. Overwriting would destroy the historical patient record. Instead, we keep the original contact name, update the Clinic Preference, set Lead Status to `New Enquiry`, and **append a CRM Note/Activity** to the contact record:  
       * *"New lead submitted by 'Anil Kumar' for Indiranagar clinic using this phone number. Existing contact name on record is 'Sunita Kumar'."*
       * This preserves CRM integrity while ensuring the sales team sees the new inquiry details.

---

## 3. Failure Points & Fallback Strategy

* **Single Biggest Failure Point:** Downstream API rate-limiting or downtime from HubSpot or Karix.
* **Fallback Architecture:** 
  1. The serverless function does not call HubSpot/Karix synchronously. Instead, it writes incoming form submissions immediately to a high-availability message queue (e.g., **AWS SQS** or **Redis BullMQ**).
  2. A queue consumer processes these leads. If HubSpot or Karix returns a `429` (Rate Limited) or `5xx` (Server Error), the message is pushed back to the queue to retry using **Exponential Backoff with Jitter**.
  3. If a lead fails after 5 retries, it enters a **Dead Letter Queue (DLQ)**. This triggers an automated Slack alert to the dev team, and logs the lead to a backup failover database (e.g., DynamoDB or a shared Google Sheet) so no lead is ever lost.

---

## 4. WhatsApp SLA (2-Minute Limit) & Monitoring

To guarantee that WhatsApp confirmation messages fire within 2 minutes:

* **SLA Risks:**
  * **Queue Backlog:** If the queue processor is clogged by an influx of traffic.
  * **Webhook/Callback Delays:** Karix API accepting the message but failing to deliver it to the handset.
* **Monitoring & Alerting Setup:**
  1. **Latency Monitoring:** Set up Datadog or AWS CloudWatch alarms on the SQS queue depth. Alert the engineering team if "Age of Oldest Message" exceeds 60 seconds.
  2. **Delivery Status Webhook:** Configure Karix callback webhooks to listen for delivery status (`delivered`, `read`, `failed`). If a message status remains `pending` or changes to `failed` for more than 90 seconds, trigger a backup SMS notification using Twilio/Karix SMS so the patient still receives an instant confirmation.
