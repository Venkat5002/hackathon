# Output Preview: Remote Patient Health Monitoring System

This file shows a clean **expected AI output format** for the prompt in `ai_project_prompt.md`.

## 1) High-Level Architecture
- **Flask Web App** with modular blueprints:
  - `auth` (login/logout/session + RBAC)
  - `admin` (users, patients, thresholds)
  - `monitoring` (vitals ingestion + live data API)
  - `alerts` (alert generation, acknowledgment, logs)
- **Mock IoT Simulator** runs every 3 seconds and posts vitals for multiple patients.
- **Rule Engine** compares incoming vitals to thresholds and computes risk score (0–100).
- **SQLite/MySQL** stores users, patients, vitals, thresholds, alerts, and notes.
- **Dashboards** fetch real-time data with AJAX polling.

## 2) Suggested Folder Structure
```text
remote-health-monitor/
├── app.py
├── config.py
├── requirements.txt
├── simulator/
│   └── iot_stream.py
├── models/
│   ├── __init__.py
│   ├── user.py
│   ├── patient.py
│   ├── vital.py
│   ├── alert.py
│   └── threshold.py
├── blueprints/
│   ├── auth/routes.py
│   ├── admin/routes.py
│   ├── doctor/routes.py
│   ├── nurse/routes.py
│   ├── patient/routes.py
│   ├── monitoring/routes.py
│   └── alerts/routes.py
├── templates/
│   ├── login.html
│   ├── admin_dashboard.html
│   ├── doctor_dashboard.html
│   ├── nurse_dashboard.html
│   └── patient_dashboard.html
├── static/
│   ├── css/styles.css
│   └── js/dashboard.js
└── database/
    └── schema.sql
```

## 3) Example Risk Scoring Logic
- Start score at `0`
- Add risk points:
  - HR < 50 or > 120: +25
  - SpO₂ < 92: +30
  - Temperature > 38.0: +20
  - Respiratory rate < 10 or > 24: +20
- Clamp to `0..100`
- Status bands:
  - `0–39` => Safe
  - `40–69` => Warning
  - `70–100` => Critical

## 4) Example Alert Rule (Critical)
Generate critical alert if any condition is true:
- SpO₂ < 90
- HR > 130 or HR < 40
- Temperature >= 39.0
- Respiratory Rate >= 28 or <= 8

Actions:
1. Insert alert row in DB.
2. Mark patient status as critical.
3. Show alert on doctor/nurse dashboards.
4. Start response timer.
5. Write notification simulation log entry.

## 5) Example API Responses
### `GET /api/vitals/P101`
```json
{
  "patient_id": "P101",
  "latest": {
    "heart_rate": 112,
    "blood_pressure": "142/92",
    "temperature": 38.2,
    "spo2": 91,
    "respiratory_rate": 24,
    "risk_score": 74,
    "status": "Critical",
    "timestamp": "2026-02-27T10:30:00"
  }
}
```

### `GET /api/alerts`
```json
[
  {
    "id": 45,
    "patient_id": "P101",
    "level": "Critical",
    "message": "Low SpO2 + fever + tachycardia",
    "acknowledged": false,
    "created_at": "2026-02-27T10:30:01"
  }
]
```

## 6) Demo Credentials
- Admin: `admin / admin123`
- Doctor: `doctor / doctor123`
- Nurse: `nurse / nurse123`
- Patient: `patient / patient123`

## 7) Run Commands
```bash
pip install -r requirements.txt
flask db upgrade
python simulator/iot_stream.py   # in one terminal
flask run                         # in another terminal
```

## 8) What to Show in Final Demo
1. Login as admin and adjust threshold.
2. Start simulator and show vitals changing every 3 seconds.
3. Trigger abnormal values and show instant alert on doctor dashboard.
4. Acknowledge alert from nurse dashboard.
5. Login as patient and show personal trend + alert history.
