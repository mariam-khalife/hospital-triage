# Hospital Emergency Triage and Bed Allocation System

A Software Design course project that models how an emergency department prioritizes patients and manages limited hospital beds. This repository contains the system design and UML diagrams, not a working application.

## System overview

The design has two platforms that connect to a shared backend through a REST API and use the same database:

- **Clinical Staff App:** Receptionists register patients, triage nurses record vital signs and assign a severity level from 1 to 5, and emergency doctors decide whether to admit, transfer, or discharge patients. The priority queue is updated when a patient's severity changes.
- **Bed Management and Admin Portal:** Bed managers search for available beds that match a patient's care needs. If no compatible bed is available, they can add the patient to a waitlist. Administrators manage treatment zones, staff accounts, severity rules, and reports.

## Diagrams

| Diagram | What it shows |
| --- | --- |
| [System architecture](Global_Architecture_corrected.drawio.png) | How the two platforms connect to the shared backend, database, and external services. |
| [Clinical staff use cases](UseCaseDiagramProject.drawio%20%281%29.png) | Registration, triage, and emergency care. |
| [Bed management and admin use cases](UseCaseDiagramProject2.drawio%20%281%29.png) | Bed allocation, resource management, and reporting. |
| [Class diagram](ClassDiagram.drawio.png) | The main classes and their relationships. |
| [Record vital signs](SequenceDiagram1.drawio.png) | How the system validates measurements, records severity, and updates the priority queue. |
| [Allocate a bed](SequenceDiagram2.drawio.png) | How the bed manager searches for a compatible bed, confirms allocation, or adds the patient to the waitlist. |

## Design patterns

- **Singleton:** One shared authentication manager.
- **Factory:** Creates waiting-time and bed-occupancy reports.
- **Decorator:** Adds care requirements such as oxygen support or isolation.
- **Observer:** Notifies clinical staff when a critical patient alert is raised.

Click a diagram to preview it on GitHub, or open the available `.drawio` source files in diagrams.net to edit them.
