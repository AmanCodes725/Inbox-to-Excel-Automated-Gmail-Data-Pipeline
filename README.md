# Inbox-to-Excel: Automated Gmail Data Pipeline

Automate fetching Gmail emails and attachments directly into Excel using **Google Apps Script** and **Power Query**. This pipeline fetches the latest emails from your inbox and transforms them into a structured Excel table automatically.

---

## 🚀 Project Overview

This project extracts Gmail email metadata and attachments into **Excel** using a Google Apps Script Web App and Power Query's **Get & Transform Data** feature. No manual downloading required — everything updates automatically with a refresh.

**Workflow:**
1. Google Apps Script fetches emails and attachments as JSON.
2. Script is deployed as a Web App URL.
3. Excel/Power BI uses Power Query to fetch and transform JSON into a table.
4. Refresh updates the table automatically.


## 🖼️ Screenshots

Below are some screenshots demonstrating the workflow of this project:

### 1. Power Query Editor with JSON Loaded
![Power Query Setup](screenshots/query_setup.png)
*Shows the JSON data fetched from Gmail Web App and ready to be expanded into a table.*

### 2. Excel Table after Transformation
![Excel Table Loaded](screenshots/loaded_table.png)
*Shows the final Excel table with email metadata and attachments after transforming JSON in Power Query.*

### 3. Optional: Decoded Attachments
![Attachments Preview](screenshots/attachments_preview.png)
*If you decode Base64 attachments, you can show them here.*
