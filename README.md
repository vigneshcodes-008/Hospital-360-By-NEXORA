# HOSPITAL 360
### AI-Powered Hospital Environmental Intelligence & Response System

**TEAM NEXORA** · Rajalakshmi Engineering College, Chennai  
**Detect Early. Prioritize Smartly. Resolve Responsibly.**

> A browser-based hospital operations prototype that connects environmental issue reporting with prioritization, staff assignment, progress tracking, and supervisor-verified closure.

[![Project](https://img.shields.io/badge/Project-Hackathon%20Prototype-0F988B)](https://github.com/vigneshcodes-008/Hospital-360-By-NEXORA)
[![Built with](https://img.shields.io/badge/Built%20with-HTML%20%7C%20CSS%20%7C%20JavaScript-142B4A)](https://github.com/vigneshcodes-008/Hospital-360-By-NEXORA)
[![Status](https://img.shields.io/badge/Status-Functional%20Front--End%20Prototype-DCA33D)](https://github.com/vigneshcodes-008/Hospital-360-By-NEXORA)

---

## 1. Project at a glance

Hospitals manage essential environmental and support activities such as cleaning, biomedical waste segregation, general waste handling, water-leak reporting, humidity monitoring, and maintenance. When reports are scattered across departments or communication channels, teams can struggle to identify urgent issues, establish ownership, coordinate a response, and confirm that work has actually been completed.

**HOSPITAL 360 demonstrates a unified report-to-verification workflow.** It brings the reporting user, hospital worker, and supervisor into one browser-based prototype, with a visible issue lifecycle and an activity history.

### The problem we address

- Delayed reporting and unclear task ownership can slow corrective action.
- Issues recurring across wards can be difficult to spot without consolidated records.
- Marking a task as complete is not the same as verifying the resolution.
- Separate communication channels can make progress and accountability harder to follow.

### Our approach

Capture a report with its location and severity, indicate a demo priority, route it for supervisor-led assignment, let the worker record progress and completion evidence, and require supervisor review before final closure.

## 2. Screenshots

The following screenshots provide a quick visual tour of the prototype.

### Landing page
![HOSPITAL 360 landing page](screenshots/landing-page.webp)

### Patient / visitor reporting
![Patient reporting and complaint tracking dashboard](screenshots/patient-dashboard.webp)

### Hospital worker workspace
![Worker task dashboard](screenshots/worker-dashboard.webp)

### Supervisor / admin workspace
![Supervisor monitoring and task assignment dashboard](screenshots/supervisor-dashboard.webp)

## 3. End-to-end workflow

```mermaid
flowchart LR
    A[Report issue] --> B[Demo priority indication]
    B --> C[Supervisor assigns worker]
    C --> D[Worker acknowledges and updates]
    D --> E[Completion submitted with evidence]
    E --> F{Supervisor review}
    F -->|Approved| G[Resolved]
    F -->|Rejected with reason| D
```

**Typical status progression:**  
`Reported → Assigned → In Progress → Awaiting Verification → Resolved`

If the submitted evidence is insufficient, the supervisor can reject the completion with a reason and return the task for rework. Key updates are intended to remain visible in the issue timeline / activity history.

## 4. Functional modules

| Module | Main capabilities |
|---|---|
| **Patient / visitor** | Select a ward or area (Ward 1–4, ICU, OPD); choose issue category and severity; enter a description; optionally attach a photo; submit a report; receive a complaint ID; track status; use the QR entry flow. |
| **Worker** | View assigned tasks; acknowledge work; start and update progress; see deadline information; submit completion with evidence / photo. |
| **Supervisor / admin** | Review the issue queue and priority labels; assign or reassign workers; monitor overdue indicators; inspect activity history; approve completion or reject it for rework. |

### Issue categories in scope

- Water leakage
- Biomedical waste
- General waste
- Humidity
- Cleaning
- Maintenance
- Emergency reporting

### Supporting usability features

- **Six language options:** English, Tamil, Hindi, Telugu, Malayalam, and Kannada.
- **Voice assistance:** speech input and read-aloud helpers where supported by the browser; typing remains available as a fallback.
- **QR entry flow:** provides a quick route into the ward-level reporting experience.
- **Dashboard indicators:** summaries for open, critical, overdue, and resolved issues.
- **Visible task lifecycle:** complaint IDs, status updates, and activity history help users follow the response process.

## 5. Priority and staff-routing approach

The current demonstration uses an **illustrative rule-based priority score**. The documented factors include issue-category base values, reported severity, ward / location, elapsed time, and recurrence-related factors. The result is shown as a Critical, High, or Normal priority indication.

Worker skill categories, work area, and availability information support a staff recommendation / assignment flow. The supervisor retains control over the assignment.

### AI transparency

The project is titled as an AI-powered concept, but the supplied build does **not** demonstrate a validated predictive AI model or a live production AI service. An assistant interface and optional external AI integration hook are described as configuration-dependent. The priority labels are rule-based demonstration logic, not model predictions.

**Safety boundary:** simulated environmental / oxygen readings and demonstration priority rules must not be used for clinical decisions or real emergency response. Established hospital protocols and qualified personnel must govern real operations.

## 6. Technology and implementation

| Layer | Technologies / responsibility |
|---|---|
| User interface | HTML5 and CSS3 |
| Application logic | Vanilla JavaScript for reports, priorities, assignments, status changes, and verification flow |
| Local demo persistence | `localStorage` / `sessionStorage` |
| QR support | QRCode.js |
| Browser integrations | Speech and notification APIs where supported |
| Development assistance | Google Antigravity and Claude |

### High-level architecture

```text
Patient / Visitor UI     Worker UI     Supervisor / Admin UI
         \                  |                  /
          +---------- Browser application ---------+
                         |
                JavaScript application logic
       (reports · priority indication · assignments
                 · status · verification)
                         |
              localStorage / sessionStorage
                    (demo records)
                         |
          QRCode.js · Browser speech / notification APIs
```

The current implementation is a browser-side demonstration. Local browser storage is not a shared database and does not provide cross-device synchronization.

## 7. How to run the prototype

1. **Clone the repository**
   ```bash
   git clone https://github.com/vigneshcodes-008/Hospital-360-By-NEXORA.git
   ```
2. Open the project folder.
3. Launch `index.html` in a modern browser.
4. Use the role / demo entry options presented by the landing page to explore the patient / visitor, worker, and supervisor experiences.

Some integrations, such as externally loaded QR support or browser speech features, may require an internet connection, browser permissions, and a compatible browser.

## 8. Suggested judging-panel demonstration

For a concise demonstration, walk through one issue from submission to verified closure:

1. **Report:** enter the patient / visitor view, choose a ward and issue category, set severity, add a description, and submit.
2. **Identify:** show the generated complaint ID and the displayed status / priority indication.
3. **Assign:** open the supervisor view and assign the issue to a suitable worker.
4. **Respond:** switch to the worker view, acknowledge the task, update progress, and submit completion evidence.
5. **Verify:** return to the supervisor view and approve the completion—or demonstrate rejection with a reason and the rework path.
6. **Review:** show the activity history and dashboard indicators.

This walkthrough highlights the project's central contribution: a connected workflow with clear ownership and a verification step, rather than an isolated complaint form.

## 9. Implementation status and limitations

| Area | Status in the supplied prototype |
|---|---|
| Role-based screens and patient report form | Implemented |
| Complaint IDs and status flow | Implemented |
| Worker task handling and supervisor review | Implemented |
| Activity history and local demo persistence | Implemented |
| Rule-based priority labels and staff recommendation | Demonstration logic |
| Environmental / oxygen monitor readings | Simulated demonstration data |
| Backend API and shared central database | Not integrated |
| Multi-device live deployment and physical sensors | Not integrated |
| Production authentication and audit infrastructure | Not integrated |
| Validated predictive AI / production AI service | Not demonstrated |

This is an academic / hackathon front-end prototype, not a production hospital system. Local records are browser-specific and should not be treated as centrally stored operational records.

## 10. Roadmap

1. Add a backend service and shared central database.
2. Implement secure authentication, role permissions, and audit logs.
3. Conduct multi-user workflow and usability testing.
4. Integrate physical sensors only after calibration and validation against reference equipment.
5. Validate operational priority rules with hospital stakeholders and domain experts.
6. Run a controlled pilot with monitoring, privacy, security, and reliability safeguards.

## 11. Team NEXORA

The following responsibilities are recorded in the team's contribution declaration.

| Team member | Documented contribution |
|---|---|
| **Vignesh** | Project research, requirements analysis, workflow planning, prototype review |
| **Dhinakar** | Website prototype development, frontend design, feature integration, technical implementation |
| **Anish** | Functional module planning, workflow testing, issue reporting module, worker assignment workflow review |
| **Kanimozhi** | Original problem statement idea, problem identification, project concept development |
| **Sruthika** | PPT creation, presentation design, slide organization, project explanation |

**Institution:** Rajalakshmi Engineering College, Chennai  
**Team:** TEAM NEXORA

## 12. Responsible deployment considerations

Before any real-world pilot, the system would require stakeholder approval, security and privacy review, minimum-necessary data collection, defined retention and backup policies, access controls, reliability testing, and validation of any sensor data. Clinical decisions and emergency response must remain governed by established hospital procedures.

---

**HOSPITAL 360 — Detect Early. Prioritize Smartly. Resolve Responsibly.**  
*Built by TEAM NEXORA as a functional front-end prototype for academic and hackathon demonstration.*
