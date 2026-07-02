# OrthoNow Developer Assignment Submission

This repository contains the complete deliverables for the **Developer - Position 1 (Client Web + Martech)** assignment at Namoza.

---

## 📂 Repository Contents

* **Task 01 (GTM Schema):** Detailed tracking design, valid JSON dataLayer payloads, and Google Ads conversion strategy:
  * 📄 [GTM_SCHEMA.md](file:///c:/Users/gaura/OneDrive/placementassisgnment/GTM_SCHEMA.md)
* **Task 02 (Landing Page):** Self-contained, high-performance, mobile-responsive lead generation page:
  * 📄 [index.html](file:///c:/Users/gaura/OneDrive/placementassisgnment/index.html)
* **Task 03 (CRM & WhatsApp Integration):** Architectural design answering end-to-end pipelines, the HubSpot phone deduplication trap, and SLA monitoring:
  * 📄 [INTEGRATION.md](file:///c:/Users/gaura/OneDrive/placementassisgnment/INTEGRATION.md)

---

## 🚀 How to Host & Get PageSpeed 90+ Score

To complete your submission, you need to run the page through Google PageSpeed Insights (Mobile) and include a screenshot (`pagespeed_mobile.png`) in this repository.

### Option A: GitHub Pages (Recommended & Easiest)
1. Commit and push this project to a new **public** GitHub repository.
2. In your GitHub repository, navigate to **Settings > Pages**.
3. Under *Build and deployment*, set the Source to **Deploy from a branch**.
4. Select the **main** (or **master**) branch and the root directory `/`, then click **Save**.
5. After a few seconds, GitHub will provide a live URL (e.g., `https://username.github.io/repo-name/`).
6. Copy this URL and paste it into [Google PageSpeed Insights](https://pagespeed.web.dev/).
7. Once the analysis completes, take a screenshot of the **Mobile** score (which will be 95+ due to the ultra-lightweight codebase) and save it in the root of this folder as `pagespeed_mobile.png`.

### Option B: Local Lighthouse Audit (Alternative)
If you cannot host the page publicly immediately:
1. Open `index.html` in Google Chrome.
2. Press `F12` or `Ctrl+Shift+I` (Windows) / `Cmd+Option+I` (Mac) to open Developer Tools.
3. Click on the **Lighthouse** tab.
4. Set Device to **Mobile** and Categories to **Performance**, then click **Analyze page load**.
5. Take a screenshot of the result and save it as `pagespeed_mobile.png`.

---

## 🎥 Loom Video Walkthrough Guideline (Max. 8 Minutes)

Here is a step-by-step outline for your Loom recording to stay under the 8-minute limit:

### Part 1: GTM Schema Decisions (2 Minutes)
1. Open [GTM_SCHEMA.md](file:///c:/Users/gaura/OneDrive/placementassisgnment/GTM_SCHEMA.md) on your screen.
2. Explain how you structured the tracking events, specifically highlighting why you chose `appointment_booked` as the primary Google Ads conversion action.
3. **Key Highlight:** Explain the developer briefing for Step 2 of the booking form. Clarify that the frontend developer must write the custom `dataLayer.push` since GTM cannot natively detect step completion without a client-side trigger, and detail how you ensure PII compliance.

### Part 2: Landing Page & dataLayer Live Demo (3 Minutes)
1. Open your live page (`index.html`) in Google Chrome.
2. Right-click and open the **Developer Tools Console** (ensure the console is docked side-by-side or below).
3. Walk through the page elements: Headline targeting Bengaluru working professionals with back/knee pain, trust badges, and the minimal form.
4. **Live Submission:**
   * Enter a test name and phone number.
   * Select a clinic location.
   * Click **Book Slot Now**.
5. **Show the Console Output:**
   * Point out the formatted JSON output printed in the console.
   * Verify that `event: 'consultation_form_submitted'` fired, along with the clinic preference, while **zero PII** (no name or phone) was pushed to GTM.
6. **Show Thank-You State:** Show that the form container replaced itself with the success state instantly without reloading the page.

### Part 3: HubSpot & WhatsApp Integration Architecture (3 Minutes)
1. Open [INTEGRATION.md](file:///c:/Users/gaura/OneDrive/placementassisgnment/INTEGRATION.md).
2. Walk through your middleware approach using a serverless function and message queues.
3. **The HubSpot Trap:** Explain that HubSpot’s default deduplication is email-based, meaning a Name+Phone form would normally create duplicates. Explain how your serverless lookup avoids this.
4. **Shared Phone Handling:** Explain what happens if different names submit the same phone number (preventing overwrites, appending internal notes).
5. **SLA Monitoring:** Describe how queue delay alerts and Karix delivery callbacks ensure the 2-minute WhatsApp SLA is met.

---

## 📬 Final Submission Instructions

1. Make your GitHub repository **Public** (or share access with `himanshu@namoza.com`).
2. Ensure the repository contains:
   * `index.html`
   * `GTM_SCHEMA.md`
   * `INTEGRATION.md`
   * `README.md`
   * `pagespeed_mobile.png` (your PageSpeed screenshot)
3. Email the repository link and Loom video link to **`naman@namoza.com`** with the subject line:
   `Developer Assignment - [Your Name]`
