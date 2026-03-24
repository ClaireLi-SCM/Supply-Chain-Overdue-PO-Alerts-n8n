# 📦 Supply Chain: Overdue PO Alerts

This is an automated tool built for supply chain and procurement teams. It automatically checks for late shipments every day and sends a clear, easy-to-read report directly to the team's email.

---

### ❓ The Problem
Manually tracking purchase orders creates two major bottlenecks:<br>
* **Efficiency Drain:** Teams waste hours every week manually auditing spreadsheets instead of focusing on strategic vendor negotiations.<br>
* **Alert Fatigue:** Many systems send "all-clear" emails every day even when zero orders are late. This leads to teams ignoring their inboxes and missing actual critical delays.

---

### ✅ The Solution
I built an automation that acts like a smart assistant. Every morning, it looks at the master list of orders and finds exactly what is late. Then, it creates a two-part report:<br>
* **A visual summary table** right in the email body so the team can see the issues immediately without opening files.<br>
* **A physical Excel spreadsheet (.xlsx)** attached to the email so analysts can download the data and work with it.<br>
* **Quick-action buttons** allowing the team to jump straight to the live Google Sheet or the main Tableau Dashboard.<br>
* **The Smart Filter:** If there are no late orders that day, the automation simply stops and stays quiet, protecting the team's inbox from spam.

---

### 🖼️ How It Looks
![Workflow Preview](Reporting_Workflow_n8n.png)

What the team gets: An email with today's date in the subject line, a formatted summary table, an Excel file attachment, and quick-access buttons.

---

### 🔍 How It Works
Here is the simple path the data takes:

1. **Schedule Trigger:** Automatically initiates the audit every morning.
2. **Fetch Overdue POs:** Pulls the latest order data directly from the master Google Sheet.
3. **Check if POs Found:** A "Safety Net" filter. If no orders are late, the workflow halts here.
4. **Format Data for Report:** Cleans and standardizes raw ERP data into a professional format.
5. **Dual-Track Processing:** Generate Email Table: Builds the visual summary for the email body.
6. **Create Excel Attachment & Upload to Cloud Drive:** Generates a full report and stores it securely.
7. **Generate Secure Link:** Unlocks file permissions and creates a clickable download link.
8. **Send Warning Alert:** Delivers the final "One-Stop" email to the procurement team.

---

### 📈 The Impact
![Workflow Preview](Report_Email_Alerts.png)
**100% Manual Work Eliminated:** Replaces manual audits, saving the team roughly 5+ hours per week.<br>
**Zero Missed Delays:** "Smart Filtering" ensures every email received is an actionable risk.<br>
**Faster Decision Making:** Stakeholders can move from a summary to a deep-dive report in one click.

---

### 🛠️ Tools Used
* **n8n:** The automation engine managing the logic and data flow.
* **Google Sheets & Drive:** For secure data storage and cloud hosting.
* **Gmail API:** To automate professional team alerts.
* **HTML/CSS:** To build the custom visual table and buttons.

---
*Developed as part of my custom Supply Chain Control Tower project.*
