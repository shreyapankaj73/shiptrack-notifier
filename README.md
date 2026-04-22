# 📦 Smart Order Shipment Email Automation Bot (UiPath)

## 🚀 Overview
Smart Order Shipment Email Automation Bot is an RPA solution built using UiPath to automate shipment email communication in e-commerce workflows. 

The bot reads shipment data from Excel, sends personalized emails via SMTP, updates records with timestamps, and generates daily summary reports—reducing manual effort and improving accuracy.

---

## 🎯 Features
- Reads shipment data from Excel  
- Sends personalized emails automatically  
- Updates records with timestamps  
- Generates daily summary reports  
- Handles exceptions:
  - Invalid email addresses  
  - Duplicate entries  
  - Missing data  

---

## 🛠️ Tech Stack
- UiPath Studio  
- Excel Automation  
- SMTP (Mail Automation)  
- Exception Handling (Try-Catch, Logging)  

---

## 📁 Project Structure
Main.xaml – Entry point  
ProcessShipment.xaml – Core logic  
SendEmail.xaml – Email automation  
UpdateExcel.xaml – Update timestamps  
GenerateReport.xaml – Summary report generation  
Data/Orders.xlsx – Input data  
Logs/ – Execution logs  

---

## ⚙️ Prerequisites
- UiPath Studio (2022 or later)  
- Required packages:
  - UiPath.Excel.Activities  
  - UiPath.Mail.Activities  

---

## ▶️ How to Run
1. Clone the repository  
2. Open in UiPath Studio  
3. Update `Orders.xlsx` with input data  
4. Configure SMTP settings  
5. Run `Main.xaml`  

---

## 📥 Input
Excel file containing:
- Customer Name  
- Email Address  
- Order ID  
- Shipment Details  

---

## 📤 Output
- Emails sent to customers  
- Updated Excel with timestamps  
- Daily summary report  
- Execution logs  

---

## 💡 Use Case
Useful for e-commerce businesses to automate shipment notifications and improve customer communication efficiency.

---

## 🔮 Future Improvements
- API integration (Shopify/Amazon)  
- UiPath Orchestrator deployment  
- Dashboard for reporting  

---

## 🙌 Acknowledgment
Thanks to mentors, teammates, and the UiPath community for their support.

---
