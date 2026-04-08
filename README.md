# 🏥 Clinic Management System – ER Diagram

This project models the database design for a clinic management system that handles appointments, consultations, diagnostics, reports, and payments.

## 📊 The ER diagram visualizes how these components interact in a real-world clinic system.

<img width="1450" height="1163" alt="clinic_er_diagram" src="https://github.com/user-attachments/assets/ade8c604-4ef3-40a5-83a8-8eab33169c21" />

## 📌 Overview

The system supports:
- Managing doctors and their specialties
- Patients booking appointments or visiting directly (walk-ins)
- Converting appointments into consultations
- Prescribing diagnostic tests during consultations
- Generating reports for prescribed tests
- Handling payments linked to consultations

## 🧱 Core Entities

- **Patients** – Clinic visitors
- **Doctors** – Medical professionals with specialties
- **Departments** – Organizational grouping of doctors
- **Appointments** – Scheduled visits
- **Consultations** – Actual doctor visits (with or without appointment)
- **Tests** – Available diagnostic tests
- **Prescriptions** – Tests prescribed during consultation
- **Reports** – Results of diagnostic tests
- **Payments** – Transactions for consultations

## 🔗 Key Concepts

- A patient can have multiple appointments and consultations  
- A consultation may or may not come from an appointment (supports walk-ins)  
- One consultation can lead to multiple diagnostic tests  
- Each prescribed test can generate a report later  
- Payments are linked to consultations  

## 🎯 Goal

The goal of this design is to model a clean and scalable clinic workflow by separating:
- **Booking (Appointments)**
- **Actual visits (Consultations)**
- **Diagnostics (Tests & Prescriptions)**
- **Results (Reports)**
- **Financials (Payments)**
