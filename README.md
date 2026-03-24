# 📦 Supply Chain: Overdue PO Alerts

This is an automated tool built for supply chain and procurement teams. It automatically checks for late shipments every day and sends a clear, easy-to-read report directly to the team's email.

---

### ❓ The Problem
Manually tracking purchase orders creates two major bottlenecks:<br>
* **Efficiency Drain:** Manual audits waste hours that should be spent on strategic vendor negotiations.<br>
* **Alert Fatigue:** Daily "all-clear" emails lead to ignored inboxes and missed critical delays.

---

### ✅ The Solution
I built a "Smart Assistant" that audits orders daily and only alerts the team when action is needed. It delivers:<br>
* **A visual summary table** right in the email for immediate status checks.<br>
* **A physical Excel spreadsheet (.xlsx)** attached to the email so analysts can download the data and work with it.<br>
* **Quick-action buttons** to jump into the master Google Sheet or Tableau Dashboard.<br>
* If zero orders are late, the system stays quiet to prevent inbox clutter.

---

### 🖼️ How It Looks
![Workflow Preview](Overdue_PO_Alerts_n8n.png.png)

---

### 🔍 How It Works
Here is the simple path the data takes:

1. **Schedule Trigger:** Automatically initiates the audit every morning.
2. **Fetch Overdue POs:** Pulls the latest order data directly from the master Google Sheet.
3. **Check if POs Found:** A "Safety Net" filter. If no orders are late, the workflow halts here.
4. **Format Data for Report:** Cleans and standardizes raw ERP data into a professional format.
5. **Generate Email Table:** Builds the visual summary for the email body.
6. **Create Excel Attachment & Upload to Cloud Drive:** Generates a full report and stores it securely.
7. **Generate Secure Link:** Unlocks file permissions and creates a clickable download link.
8. **Send Warning Alert:** Delivers the final "One-Stop" email to the procurement team.

---

### 📈 The Impact
* **100% Manual Work Eliminated:** Replaces manual audits, saving the team roughly 5+ hours per week.<br>
* **Zero Missed Delays:** "Smart Filtering" ensures every email received is an actionable risk.<br>
* **Faster Decision Making:** Stakeholders can move from a summary to a deep-dive report in one click.<br><br>
![Workflow Preview](Report_Email_Alerts.png)

---

### 🛠️ Tools Used
* **n8n:** The automation engine managing the logic and data flow.
* **Google Sheets & Drive:** For secure data storage and cloud hosting.
* **Gmail API:** To automate professional team alerts.
* **HTML/CSS:** To build the custom visual table and buttons.

---
*Developed as part of my custom Supply Chain Control Tower project.*
