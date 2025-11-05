🩸 BloodBridge – Bridging Donors, Hospitals & Patients

BloodBridge is a low-code healthcare workflow application built on the ServiceNow platform.  
It automates blood donor matching, hospital request approvals, and notification processes, reducing manual delay during medical emergencies.


 📌 Problem Statement
Finding a matching blood donor during emergencies is a time-consuming and unorganized process.  
Hospitals depend on manual calls, old records, or external sources, which may risk patient lives.


 ✅ Solution Overview
BloodBridge provides an automated, centralized workflow to connect donors, hospitals, and patients using ServiceNow Flow Designer.

✔️ Donor registration with blood group details  
✔️ Auto-matching of donors based on blood type  
✔️ Workflow-based approval and request tracking  
✔️ Email notification to matched donor and hospital  
✔️ Role-based access for Admin, Hospital, and Donor  


 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Platform | ServiceNow |
| Automation | Flow Designer |
| UI Builder | App Engine Studio |
| Database | ServiceNow Tables |
| Notifications | Email Triggering |
| Access Control | Roles & Policies |



🗂️ Data Model (Tables)

| Table | Purpose |
|-------|---------|
| Donor | Stores donor info & blood group |
| Hospital | Stores hospital requester details |
| Request | Stores patient blood request data |
| Match Log | Records successful donor mapping |


🔁 Workflow (Process Flow)
Hospital / Patient → Creates Blood Request
↓
System → Matches Donor by Blood Group
↓
Auto-Approval Flow + Email Notification
↓
Donor & Hospital Informed → Donation Completed




👥 Roles & Access

| Role | Permissions |
|------|-------------|
| Admin | Full access to all records & workflows |
| Hospital | Raise and track blood requests |
| Donor | Register/update donor profile and availability |

---

 📊 Key Features

- 100% automated donor–request matching  
- Centralized digital record of donors and requests  
- Real-time status tracking for hospitals  
- Automatic email alert system  
- No manual donor searching required  
- Built fully using low-code (no traditional coding)

---

🔮 Future Enhancements

- Live donor location via Maps API  
- SMS notification support (Twilio / Msg91)  
- Mobile-friendly UI version  
- Urgency-based priority system  
- Donor eligibility check (age, last donation date, etc.)



👩‍💻 Developed By  
  Boya Vandana
  B.Tech – CSE (AI & ML)


📌 Note  
This is a ServiceNow low-code application, so no traditional frontend/backend source code is stored in this repository.  
All workflows, forms, and tables are built inside the ServiceNow instance.  


