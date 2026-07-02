# Task 01 - GTM Event Schema & Funnel Tracking Design
**Client:** OrthoNow (9 Orthopaedic Clinics)  
**Deliverable:** GTM Event Schema & Funnel Tracking Architecture  

---

## 1. Complete GTM Event Schema

Below is the structured schema for all key user interactions on the OrthoNow website.

| Event Name | GTM Trigger Type | Key Parameters (min. 3 per event) | GA4 Destination (Report / Audience) |
| :--- | :--- | :--- | :--- |
| **`booking_step_complete`** | Custom Event<br>Event Name: `booking_step_complete` | 1. `step_number` (Integer)<br>2. `step_name` (String)<br>3. `clinic_location` (String)<br>4. `specialty` (String) | **Report:** Explore > Funnel Exploration<br>**Audience:** "Booking Initiators" (Completed Step 1/2) |
| **`appointment_booked`** | Custom Event<br>Event Name: `appointment_booked` | 1. `booking_id` (String)<br>2. `clinic_location` (String)<br>3. `specialty` (String)<br>4. `preferred_date` (String) | **Report:** Engagement > Conversions<br>**Audience:** "Converted Patients" (Excluded from remarketing) |
| **`call_now_clicked`** | Just Clicks - Links Only<br>Click URL starts with `tel:` | 1. `click_url` (String - link target)<br>2. `link_text` (String - text clicked)<br>3. `page_path` (String - URL location)<br>4. `clinic_location_context` (String) | **Report:** Engagement > Events<br>**Audience:** "High-Intent Callers" (For search remarketing) |
| **`whatsapp_chat_clicked`** | Just Clicks - Links Only<br>Click URL contains `wa.me` | 1. `click_url` (String - link target)<br>2. `link_text` (String - e.g., "Chat now")<br>3. `page_path` (String - page origin) | **Report:** Engagement > Events<br>**Audience:** "WhatsApp Engagers" |
| **`patient_guide_downloaded`**| Custom Event<br>Event Name: `patient_guide_form_submitted` | 1. `form_id` (String)<br>2. `guide_name` (String - file name)<br>3. `page_path` (String - where downloaded)<br>4. `lead_segment` (String - "Patient Guide") | **Report:** Engagement > Events<br>**Audience:** "Information Seekers" (Targeted with educational ads) |
| **`clinic_location_viewed`** | Page View (DOM Ready)<br>Page Path matches regex `^/clinics/.*` | 1. `page_path` (String)<br>2. `clinic_name` (String - Indiranagar, etc.)<br>3. `city` (String - Bengaluru/Hyderabad/Chennai) | **Report:** Engagement > Pages and Screens<br>**Audience:** "Location-Specific Prospects" (Geo-specific campaigns) |
| **`blog_scroll_depth`** | Scroll Depth (Percentages: 25, 50, 75, 90) | 1. `scroll_threshold` (Integer - 25/50/75/90)<br>2. `page_path` (String)<br>3. `article_title` (String - page title)<br>4. `time_on_page` (Integer - seconds elapsed) | **Report:** Engagement > Events<br>**Audience:** "Engaged Readers" (Eligible for upper-funnel ads) |

> [!WARNING]
> **PII Compliance:** Never pass personally identifiable information (PII) like phone numbers, names, or email addresses into Google Tag Manager or Google Analytics 4. GA4 has strict privacy policies, and sending PII can lead to account suspension. PII should only be sent directly to your secure CRM (HubSpot) via secure APIs.

---

## 2. 3-Step Booking Form Funnel Tracking

### Who Writes the dataLayer Push?
The **frontend developer** must write the code that triggers the custom `dataLayer.push` from the website's client-side JavaScript. 
GTM is a listener; it cannot natively detect multi-step form steps, validation states, or selected values unless they are explicitly pushed to the `window.dataLayer` array at the exact moment the user completes each step.

### Developer Briefing: Implementing Step 2
To brief the frontend developer to implement Step 2 tracking:
1. **Trigger Condition:** The dataLayer push must fire *only* when the user clicks the "Continue" button on Step 2 **AND** client-side validation passes (i.e., the user has entered a valid Name, Phone number, and Preferred Date). If validation fails, do *not* fire the event.
2. **Exclusion of PII:** Ensure the Name and Phone Number fields are **not** passed in the JSON payload. Instead, only pass the metadata: the preferred date, step number, step name, and the state inherited from Step 1 (clinic location and specialty).
3. **Payload Structure:** Provide the developer with the exact JSON structure below.

### dataLayer JSON Payloads (Valid JSON)

#### Step 1: Location & Specialty Selected (Completed)
```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Replacement"
}
```

#### Step 2: Contact Info & Preferred Date Entered (Completed & Validated)
```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_info_entered",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Replacement",
  "preferred_date": "2026-07-15"
}
```

#### Step 3: Confirmation / Booking Complete
```json
{
  "event": "appointment_booked",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "booking_id": "BK-2026-9812",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Replacement",
  "preferred_date": "2026-07-15"
}
```

---

## 3. GA4 Funnel Exploration Setup

To surface step-level drop-offs in Google Analytics 4:
1. Navigate to **Explore** and select **Funnel Exploration**.
2. Define the funnel steps using the events and parameters defined above:
   - **Step 1 (Select Location & Specialty):** Event name = `booking_step_complete` AND parameter `step_number` = `1` (or parameter `step_name` = `location_specialty_selected`).
   - **Step 2 (Enter Contact Info & Date):** Event name = `booking_step_complete` AND parameter `step_number` = `2` (or parameter `step_name` = `contact_info_entered`).
   - **Step 3 (Booking Confirmed):** Event name = `appointment_booked`.
3. In GA4, ensure that custom dimensions have been registered for `step_number`, `step_name`, `clinic_location`, and `specialty` under **Admin > Custom Definitions > Custom Dimensions** so that GA4 can filter and break down the funnel by location or specialty.
4. Toggle on **Show elapsed time** and **Make open funnel** (if you want to track users joining mid-way, though a closed funnel is standard here) to see the drop-off rates and completion percentages between steps.

---

## 4. Google Ads Conversion Import Selection

### Selected Conversion Action: `appointment_booked` (Step 3)

### Why this event over the others?
1. **Highest Intent & Business Value:** A completed booking (`appointment_booked`) represents a high-intent, qualified lead who has consented, provided booking details, and confirmed their appointment. Optimizing campaigns for this event ensures Google Ads' Smart Bidding (Target CPA / Maximize Conversions) prioritizes users who actually convert into clinic visits, rather than window shoppers.
2. **Avoiding Wasteful Spend:** If we optimized for Step 1 (`location_specialty_selected`) or Step 2 (`contact_info_entered`), Google Ads would optimize for users who initiate the form but drop off. This leads to high click volumes and lead numbers but poor actual clinic bookings, driving up the cost-per-acquisition (CPA).
3. **Primary vs. Secondary Actions:** We will import `appointment_booked` as the **Primary Conversion Action** (used for bidding optimization). The other events, like `call_now_clicked` or `patient_guide_downloaded`, will be set as **Secondary Conversion Actions** (observed for tracking and attribution, but not used by Google’s bidding algorithms to adjust search bids).
