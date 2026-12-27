# HOSPITAL 360 – AI-Powered Hospital Environmental Intelligence & Response System

**TEAM NEXORA** · Rajalakshmi Engineering College, Chennai  
**Tagline:** *Detect Early. Prioritize Smartly. Resolve Responsibly.*

HOSPITAL 360 is a browser-based prototype that demonstrates a coordinated workflow for reporting, prioritizing, assigning, tracking, and verifying hospital environmental issues.

## Screenshots

### Landing page
![HOSPITAL 360 landing page](screenshots/landing-page.webp)

### Patient / visitor dashboard
![Patient reporting and complaint tracking dashboard](screenshots/patient-dashboard.webp)

### Hospital worker dashboard
![Worker task dashboard](screenshots/worker-dashboard.webp)

### Supervisor dashboard
![Supervisor monitoring and task assignment dashboard](screenshots/supervisor-dashboard.webp)

## Project Workflow

1. A patient or visitor reports an issue by selecting the ward, problem type, and severity.
2. The system creates a complaint ID and displays its status.
3. A supervisor reviews the report and assigns or reassigns a worker.
4. The assigned worker acknowledges the task and updates its progress.
5. The supervisor reviews the task and verifies completion.

## Key Features Demonstrated

- Separate patient/visitor, hospital worker, and supervisor experiences.
- Issue reporting with ward, issue type, severity, description, and optional photo.
- Complaint IDs and complaint status tracking.
- Worker task acknowledgement and progress updates.
- Supervisor assignment and reassignment workflow.
- Activity history and resolution verification flow.
- QR-based ward entry flow.
- Multi-language interface and browser speech helpers.
- Dashboard with simulated environmental readings.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser storage for local demonstration data
- QRCode.js (loaded externally)
- Browser speech and notification APIs where supported

## Run Locally

1. Clone or download this repository.
2. Open `index.html` in a modern web browser.
3. Use the demo role/login options shown on the landing page.

Some browser features may require an internet connection or browser permission.

## Prototype Limitations

This repository contains an academic demonstration prototype, not a production hospital monitoring system.

- Environmental and patient oxygen readings shown in the supervisor view are simulated demo data.
- Priority scoring uses illustrative demo rules; it is not clinically validated predictive AI.
- The prototype does not demonstrate a production backend, shared multi-user database, physical sensor integration, or production-grade authentication.
- Do not use displayed readings or workflows for real clinical or emergency decisions.

## Future Scope

- Backend and secure database integration.
- Real-time sensor and IoT integration.
- Stronger authentication and role-based access control.
- Deployment and testing in a controlled hospital environment.
- Validation of prioritization rules with appropriate domain experts.

---

*Created by TEAM NEXORA for academic demonstration and learning purposes.*
