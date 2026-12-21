# DisasterGuard
### Web-Based AR Disaster Management and Emergency Navigation System Using AI

![DisasterGuard Banner](banner.png)

## Overview

DisasterGuard is a web-based disaster management and emergency navigation system designed to support emergency response during events such as floods, wildfires, earthquakes, and road blockages.

The system combines a web-based emergency command centre, hazard-aware route planning, safe-shelter selection, risk assessment, citizen incident reporting, and augmented reality (AR) navigation.

## Key Features

- **Emergency Command Centre:** Displays disaster information, active hazards, safe zones, and emergency status.
- **Hazard Management:** Supports the management of hazard markers and review of citizen-submitted reports.
- **Hazard-Aware Route Planning:** Generates evacuation waypoints and adjusts candidate waypoints around identified hazard areas.
- **Safe-Shelter Selection:** Ranks available shelters based on geographic distance and filters out shelters that are closed or full.
- **Risk Assessment:** Uses weighted empirical risk calculations for flood, wildfire, and road-blockage scenarios.
- **Citizen Incident Reporting:** Allows citizens to submit reports for dispatcher review.
- **AR Emergency Navigation:** Displays route guidance using directional markers and a destination beacon.
- **Web AR Support:** Provides a browser-based AR viewing option.

## System Architecture

| Layer | Description |
|---|---|
| Web Interface | HTML, CSS, JavaScript, Bootstrap, Leaflet.js, Chart.js |
| Application Layer | Python and FastAPI |
| Database Layer | MySQL |
| Native AR Client | Unity, C#, AR Foundation and ARCore |
| Web AR Client | HTML5 camera API and canvas-based viewer |
| Security | JWT authentication, bcrypt password hashing and role-based access |

## System Workflow

1. The system receives disaster information and citizen incident reports.
2. Dispatchers review submitted reports before activating hazard markers.
3. The system identifies relevant hazards and available safe shelters.
4. Candidate evacuation waypoints are adjusted around hazard areas.
5. Available shelters are ranked using geographic distance.
6. Route guidance is presented through the web interface.
7. Users can open the AR viewer for visual navigation assistance.

## Risk Assessment Approach

DisasterGuard uses weighted empirical formulas to estimate risk for different hazard scenarios:

- Flood risk
- Wildfire risk
- Road-blockage and landslide risk

These calculations are explainable, weighted risk estimates. They should not be interpreted as predictions from a trained or independently validated machine-learning model.

## Screenshots – Application Outputs

The following screenshots demonstrate the application interfaces and outputs described in the project report.

<img width="672" height="312" alt="image" src="https://github.com/user-attachments/assets/a0f885e7-8239-4b0d-bf30-46cd06573f7f" />

### 1. Web Command-Centre Dashboard

<img width="711" height="547" alt="image" src="https://github.com/user-attachments/assets/af80c34d-b892-4b42-ab2e-b941a93582a4" />

### 2. Report Moderation and Hazard Management

<img width="731" height="490" alt="image" src="https://github.com/user-attachments/assets/99bea8ee-01eb-495f-9164-0138fbeadf7f" />

### 3. Route Planning and Shelter Selection

<img width="675" height="481" alt="image" src="https://github.com/user-attachments/assets/f1c9ef36-cc6d-4ca4-a5f8-69cbb759b744" />

### 4. Web AR Viewer

<img width="662" height="462" alt="image" src="https://github.com/user-attachments/assets/ee08f70d-4c2e-4ad3-b359-a135f9872ae5" />

### 5. AR Navigation Viewport

<img width="587" height="361" alt="image" src="https://github.com/user-attachments/assets/25120f73-aa91-4fab-9283-52b26ccafbe4" />

### 6. Citizen Incident Report

<img width="676" height="462" alt="image" src="https://github.com/user-attachments/assets/7fd2cd87-65b5-4d0f-9471-d83c82f4da6a" />

<img width="667" height="596" alt="image" src="https://github.com/user-attachments/assets/ae526d9b-abdf-410b-b95e-987c7cf6e5dc" />

## Output Screenshots 

<img width="738" height="455" alt="image" src="https://github.com/user-attachments/assets/357f7ede-7313-4293-a02e-5d2b337d6e57" />

<img width="672" height="662" alt="image" src="https://github.com/user-attachments/assets/0d92993c-47ea-4b68-b635-8bb75ba418b7" />

<img width="637" height="402" alt="image" src="https://github.com/user-attachments/assets/7e1d3cd0-79a5-4584-8a7a-32a8491f2671" />

## Security and Privacy

The proposed security mechanisms include:

- JWT bearer-token authentication
- bcrypt password hashing
- Role-based endpoint protection
- Logging of administrative actions

Location and camera permissions should be handled carefully, and sensitive information should not appear in public screenshots.

## Limitations

- Route waypoint adjustments do not guarantee that every route segment avoids a hazard.
- The prototype does not establish complete road-network-based routing.
- Risk weights and thresholds require further validation.
- AR guidance may be affected by GPS and compass inaccuracies.
- Citizen reports require dispatcher review.
- Performance under large-scale concurrent usage has not been established.
- A controlled human-participant evaluation remains future work.

## Future Enhancements

- Integrate road-network routing.
- Validate and improve the risk-assessment weights.
- Improve AR positioning and sensor calibration.
- Add offline emergency communication support.
- Improve citizen-report verification and duplicate detection.
- Conduct controlled usability and evacuation-navigation studies.
- Perform large-scale performance and load testing.

## Technology Stack

**Backend:** Python, FastAPI, Pydantic, SQLAlchemy, MySQL

**Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5, Leaflet.js, Chart.js

**AR Development:** Unity 6, C#, AR Foundation, Google ARCore

**Web AR:** HTML5 Camera API and Canvas

**Security:** JWT, bcrypt, role-based access control

## Academic Project Information

- **Project:** DisasterGuard
- **Course:** Augmented Reality and Virtual Reality
- **Academic Year:** 2026–2027

## Team Menbers
- Prithiga-tech
- Christina berly

## Project Status

Academic prototype demonstrating disaster-management workflows, hazard-aware evacuation waypoint planning, shelter selection, risk estimation, and AR navigation concepts.

---

*Disclaimer: DisasterGuard is an academic prototype and is not a replacement for official emergency alerts, professional emergency services, or verified evacuation instructions.*
