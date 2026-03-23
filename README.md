# 📦 Supply Chain: Overdue PO Alerts

This is an automated tool built for the supply chain and procurement teams. It automatically checks for late shipments every day and sends a clear, easy-to-read report directly to the team's email.

---

### ❓ The Problem
Tracking Purchase Orders by hand takes up way too much time. When teams have to manually read through spreadsheets to find late deliveries, mistakes happen, and shipments get delayed. Also, a lot of automated systems are annoying—they send out blank warning emails even when everything is on time, causing people to ignore them.

---

### ✅ The Solution
I built an automation that acts like a smart assistant. Every morning, it looks at the master list of orders and finds exactly what is late. Then, it creates a two-part report:
1. **A quick summary table** right in the email so the team can see the issues immediately.
2. **An Excel spreadsheet attached to the email** so analysts can download the data and work with it.

Best of all, it has a "smart filter." If there are no late orders that day, the automation simply stops and stays quiet, protecting the team's inbox from spam.

---

### 🖼️ How It Looks
![Workflow Preview](Overdue_alerts_n8n_workflow.png)
*(Note: Add a screenshot of your clean n8n canvas here)*

**What the team gets:** An email with today's date in the subject line, a summary table, an Excel file, and a button to update the main Tableau Dashboard.

---

### 🔍 How It Looks
Here is the simple path the data takes:

1. **Schedule:** Wakes up automatically every morning.
2. **Get Data (Google Sheets):** Reads the master list of all current orders.
3. **Filter (The Safety Net):** Checks if any orders are actually past their due date. If zero orders are late, it stops right here.
4. **Clean Up:** Formats the text so it looks professional (like changing "po_num" to "PO Number").
5. **Split the Work:** * *Path A:* Creates the visual table for the email.
   * *Path B:* Turns the data into a real Excel (.xlsx) file.
6. **Package it Up:** Combines the table and the Excel file together into one package.
7. **Send (Gmail):** Emails the final package to the team.

---

### 🛠️ Tools Used
* **n8n:** The automation platform that runs all the steps.
* **Google Sheets:** Where the original order data lives.
* **Gmail:** To send the alerts.

---
*Developed as part of my custom Supply Chain Control Tower project.*
