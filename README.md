# Hospital Management System — CSC 302

A database-design coursework project for a hospital management system. This repository contains the project’s ER diagram and use-case diagram as editable draw.io files. It does **not** currently contain a deployable hospital-management application.

## Design overview

The ER diagram models doctors, patients, appointments, departments, rooms, and treatments. The use-case diagram describes workflows for administrators, medical staff, non-medical staff, and patients, including patient registration, appointment scheduling, medical records, treatments, and room assignment.

These files document a proposed design. They do not prove that every workflow or relationship has been implemented or validated against a running database.

## Diagrams

- [Entity relationship diagram](./CSC302%20ERD.drawio)
- [Use-case diagram](./CSC302%20USE-CASE.drawio)

To view or edit a diagram, open [app.diagrams.net](https://app.diagrams.net/) and choose **Open Existing Diagram**, then select the `.drawio` file from this repository. The diagrams can also be reviewed as source XML in GitHub.

## Files

| File | Purpose |
| --- | --- |
| `CSC302 ERD.drawio` | Editable entity and relationship model |
| `CSC302 USE-CASE.drawio` | Editable actor and workflow model |
| `README.md` | Project scope, contents, and diagram instructions |

## Current scope and next steps

This is a design deliverable, not a running system. A future implementation would need a database schema and migrations, application/API code, authentication and role-based access, validation, privacy controls for medical information, and tests. Those parts are not included in this repository today.

## Local use

No package installation or build step is required. Clone or download the repository, then open either `.drawio` file in diagrams.net.