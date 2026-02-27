# Prompt: Build a Remote Patient Health Monitoring System (Flask + Python)

You are an expert full-stack engineer. Build a complete **Remote Patient Health Monitoring System** for an academic project using **Python + Flask + SQLite/MySQL + HTML/CSS/JS**.

## 1) Core Objective
Create an intelligent monitoring agent that:
- Continuously receives **mock IoT patient vitals** every **3 seconds**.
- Processes data in near real time.
- Detects abnormal conditions using configurable thresholds.
- Generates emergency alerts automatically.
- Shows role-based dashboards with live vitals.

## 2) Mandatory Tech Stack
- Backend: Python
- Web Framework: Flask
- Database: SQLite (default) with option to switch to MySQL
- Frontend: Flask templates + HTML/CSS/JavaScript
- APIs: REST endpoints
- Real-time updates: AJAX polling (required), WebSocket optional

## 3) Authentication + Roles
Implement login with role-based access control.

### Required roles
- Admin
- Doctor
- Nurse/Caregiver
- Patient

### Login behavior
- Single login page with role selection (preferred) OR separate login pages.
- Session-based authentication.
- Unauthorized role access must be blocked.
- Logout route required.

### Suggested routes
- `/login`
- `/logout`
- `/admin/dashboard`
- `/doctor/dashboard`
- `/nurse/dashboard`
- `/patient/dashboard`

## 4) Vitals to Simulate and Monitor
Generate and process these vitals for each patient every 3 seconds:
1. Heart Rate (BPM)
2. Blood Pressure (Systolic/Diastolic)
3. Body Temperature (°C)
4. Oxygen Saturation (SpO₂ %)
5. Respiratory Rate (breaths/min)

Optional advanced vitals:
- ECG rhythm status (normal/irregular)
- Activity level / fall detection
- Blood glucose
- Stress score

### Example payload format
```json
{
  "patient_id": "P101",
  "heart_rate": 85,
  "blood_pressure": "120/80",
  "temperature": 37.0,
  "spo2": 97,
  "respiratory_rate": 16,
  "timestamp": "2026-02-27T10:30:00"
}
```

## 5) Safe Ranges + Alert Levels
Use admin-configurable thresholds. Initialize defaults:
- Heart Rate: 60–100 BPM
- SpO₂: >= 95%
- Temperature: 36.5–37.5 °C
- Respiratory Rate: 12–20 breaths/min

Alert levels:
- Normal
- Warning
- Critical

Trigger alerts automatically when thresholds are crossed.

## 6) Emergency Workflow Automation
When critical values occur:
- Create alert record in DB.
- Show alert immediately on doctor + nurse dashboards.
- Mark patient status as critical (red indicator).
- Start response timer in UI.
- Log simulated notification event (SMS/email simulation log).

## 7) Patient & Medical Information Model
Store these non-vital details:
- Patient ID, name, age, gender, contact
- Medical history, diseases, allergies, medications
- Emergency contact, assigned doctor, hospital details

## 8) Admin Features
Admin can:
- Add/remove/manage users (doctor, nurse, patient)
- Add/remove/manage patients
- Configure thresholds dynamically
- View all alerts and system status

## 9) Doctor Features
Doctor can:
- View assigned patients
- Monitor live vitals and trends
- Receive and review alerts
- View patient history

## 10) Nurse Features
Nurse can:
- Monitor live vitals
- Acknowledge alerts
- Add/update observation notes

## 11) Patient Features
Patient can:
- View personal vitals and trends
- View personal alert history
- View/update profile (basic)

## 12) Database Design (minimum tables)
Design and implement tables/models for:
- users
- roles
- patients
- vitals
- alerts
- thresholds
- notes (for nurse/doctor comments)

Include schema and seed data for demo users:
- `admin/admin123`
- `doctor/doctor123`
- `nurse/nurse123`
- `patient/patient123`

## 13) Innovation Feature: Health Risk Score
Implement risk score (0–100) computed from vitals.
Example logic:
- high HR + low SpO₂ + fever => high risk

Risk bands:
- 0–39: Safe (green)
- 40–69: Warning (yellow)
- 70–100: Critical (red)

Show risk score on dashboard with color indicator.

## 14) UI Requirements
Dashboards should include:
- Live vitals cards
- Patient status color indicators
- Risk score meter/badge
- Alert feed panel
- Patient list (for staff)
- Trend charts (basic JS charting acceptable)
- Last updated timestamp

## 15) API Requirements
Provide REST endpoints such as:
- `POST /api/vitals` (ingest/simulated)
- `GET /api/vitals/<patient_id>`
- `GET /api/alerts`
- `POST /api/alerts/<id>/ack`
- `GET/POST /api/thresholds`

## 16) Mock IoT Stream Engine
Build a simulator module that:
- Runs continuously.
- Generates vitals every 3 seconds for multiple patients.
- Produces realistic random fluctuations.
- Occasionally injects abnormal values for alert demo.

## 17) Final Deliverables
Return:
1. Complete source code.
2. Project structure tree.
3. Database schema/migrations.
4. Setup instructions and run commands.
5. Demo credentials.
6. Brief architecture explanation.
7. Screenshots of login and each dashboard.
8. Sample alert scenario walkthrough.

## 18) Quality Constraints
- Clean modular architecture (`auth`, `monitoring`, `alerts`, `admin`, etc.).
- Use comments/docstrings where needed.
- Handle validation and bad input safely.
- Keep implementation simple, readable, and demo-friendly.

## 19) Output Format You Must Follow
When you respond, provide in this order:
1. High-level architecture
2. Folder structure
3. Full code by file
4. DB schema
5. How to run
6. Test/demo steps
7. Future enhancements

If a feature is optional or simplified, clearly mention assumptions.
