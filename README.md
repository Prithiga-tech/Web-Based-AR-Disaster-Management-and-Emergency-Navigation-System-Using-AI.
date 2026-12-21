![<img width="2048" height="768" alt="image" src="https://github.com/user-attachments/assets/942d9bb8-6495-4f40-acbe-c83b5a94681b" />](banner.png)


#  DisasterGuard
### AI-Assisted Disaster Management & AR Emergency Navigation System

<p align="center">
  An academic project focused on smarter emergency response through hazard-aware navigation, intelligent risk estimation, and augmented reality.
</p>

---

##  Overview

**DisasterGuard** is a web-based disaster management and emergency navigation system designed to support civilians and emergency coordinators during disasters such as floods, wildfires, earthquakes, and road blockages.

The project integrates hazard-aware route planning, emergency shelter selection, explainable risk estimation, citizen incident reporting, and Augmented Reality (AR) navigation into a unified framework.

##  Objectives

- Develop a web-based disaster management platform.
- Generate navigation routes that avoid marked hazard zones.
- Identify suitable emergency shelters based on availability and distance.
- Estimate risks associated with multiple disaster scenarios.
- Enable citizen incident reporting with dispatcher verification.
- Provide AR-based spatial navigation guidance.

##  Key Features

###  Hazard-Aware Navigation
Generate alternative navigation waypoints while considering active hazard locations and their severity.

###  Emergency Shelter Selection
Filter unavailable or full shelters and rank eligible shelters according to geographic distance.

###  Explainable Risk Estimation
Estimate flood, wildfire, and road-blockage/landslide risks using weighted empirical models.

###  Citizen Incident Reporting
Allow citizens to report incidents for review by emergency coordinators.

###  Dispatcher Management
Provide a verification workflow for reviewing reports and managing active hazard information.

###  Augmented Reality Navigation
Present route direction cues and destination markers through AR-based interfaces.

###  Emergency Alerts
Support emergency notifications and disaster-related information sharing.

##  System Architecture

The proposed framework follows a three-tier architecture:

1. **Client Layer**
   - Web command centre
   - Mobile AR client
   - Browser-based Web AR viewer

2. **Application Layer**
   - FastAPI backend
   - Authentication and authorization
   - Navigation engine
   - Risk estimation engine
   - Alert management

3. **Database Layer**
   - MySQL database
   - User information
   - Hazard records
   - Shelter information
   - Incident reports
   - Route and system logs

##  Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Frontend | HTML5, CSS3, JavaScript |
| UI Framework | Bootstrap 5 |
| Database | MySQL 8.0 |
| Maps | Leaflet.js |
| Data Visualization | Chart.js |
| Native AR | Unity 6, AR Foundation, ARCore |
| Web AR | HTML5 Camera API, Canvas |
| Authentication | JWT, Role-Based Access Control |

##  Project Workflow

1. User accesses the disaster management platform.
2. Location and active hazard information are retrieved.
3. Citizens can submit incident reports.
4. Dispatchers review and verify submitted reports.
5. Available emergency shelters are identified.
6. Hazard-aware route waypoints are generated.
7. Navigation information is presented through maps or AR guidance.
8. Emergency information and administrative activities are managed.

##  Project Contributors

- **Prithiga-Tech**
- **Simon Christina Berly**

##  Academic Information

- **Course:**  Augmented Reality and Virtual Reality
- **Academic Year:** 2026–2027

##  Project Status

Academic project showcase.

Implementation details and technical documentation are described at a high level here. Source code and additional implementation evidence are not published in this repository.

##  Disclaimer

DisasterGuard is an academic decision-support prototype and is not a certified emergency response service. Users should follow official emergency instructions.

---

<p align="center">
  **DisasterGuard – Making Emergency Navigation Smarter Through AR and Intelligent Risk Assessment.**
</p>
