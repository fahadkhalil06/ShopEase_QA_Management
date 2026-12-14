# ShopEase QA Management — Jira Portfolio Project

A hands-on Software Quality Assurance (SQA) learning project demonstrating how Jira can be used to organize QA work, manage tasks, and track defects through a Kanban workflow.

> **Project context:** ShopEase is a fictional e-commerce application used for learning and portfolio practice. Jira activities and the defect scenario documented here are training exercises, not work performed for a real customer or production team.

## Project at a Glance

| Item | Details |
|---|---|
| Project name | ShopEase QA Management |
| Jira project key | `SQM` |
| Platform | Jira Cloud |
| Project template | Kanban |
| Project management type | Team-managed |
| Project area | Software QA task and defect management |
| Project type | Personal learning / portfolio project |

## Purpose

The purpose of this project is to practise a structured QA workflow in Jira and understand how an SQA team can organize testing-related work in a shared project space.

The project focuses on:

- Creating and describing Jira work items.
- Assigning responsibility and setting priority.
- Organizing work on a Kanban board.
- Recording progress through comments and status changes.
- Creating a defect record with reproduction details.
- Practising a simulated defect investigation, retest, and closure.

## Tools and Concepts

- **Jira Cloud** — project and work-item management.
- **Kanban** — visual tracking of work through workflow columns.
- **Jira work items** — task and bug records.
- **Workflow statuses and transitions** — tracking work from To Do to In Progress and Done.
- **Comments and activity history** — recording updates and work-item discussions.

## Project Activities

### 1. Project setup

- Created the `ShopEase QA Management` Jira project.
- Selected a Kanban template and team-managed project type.
- Used the project key `SQM` to identify work items.

### 2. Task management — `SQM-1`

**Title:** Review ShopEase Login Test Scenarios

Practised creating a task with a clear summary and description, assigning it, setting its priority, adding a progress comment, and updating its status on the Kanban workflow.

### 3. Defect management — `SQM-2`

**Title:** Password is displayed in plain text instead of masked characters

Created a structured **simulated training defect** to practise documenting a defect. The record covered the issue summary, description, preconditions, test data, reproduction steps, expected result, actual result, priority, and ownership.

The project then used this example to practise comments, status transitions, a simulated developer update, and a simulated QA retest before moving the work item to Done.

> **Important:** `SQM-2` is a fictional defect created for Jira training. The developer fix and QA retest were simulated in the learning exercise; no real application defect was discovered or fixed through this Jira item.

### 4. Requirements-review exercise

Prepared a practice task description for reviewing ShopEase requirements, identifying unclear or conflicting points, recording clarification questions, and defining acceptance criteria. This was a learning exercise; it does not represent an actual customer meeting or stakeholder sign-off.

## Example Work Items

| Key | Type | Work item | Practice activity |
|---|---|---|---|
| `SQM-1` | Task | Review ShopEase Login Test Scenarios | Task creation, assignment, priority, comments, and status update |
| `SQM-2` | Bug | Password is displayed in plain text instead of masked characters | Simulated defect documentation, status tracking, retest discussion, and closure |

The work-item keys above refer to records in the author's Jira practice project. They are not publicly accessible Jira links.

## Workflow Practised

The project used a simple Kanban workflow:

`To Do` → `In Progress` → `Done`

The training defect was also used to discuss the wider defect-management sequence: report a defect, assign it for investigation, receive a fix update, retest, and close only when verification succeeds. The developer and retest portions of `SQM-2` were simulations.

## Skills Practised

- Jira project setup and navigation.
- Kanban board usage.
- Work-item creation and organization.
- Task assignment and prioritization.
- Defect-report structure and documentation.
- Comments, status changes, and activity tracking.
- Basic understanding of defect life cycle and QA retesting.
- Writing clearer task descriptions and acceptance criteria.

## Evidence and Screenshots

Screenshots can be added to `docs/screenshots/` and linked here as the project develops. Recommended evidence:

1. Jira project overview.
2. Kanban board showing project work items.
3. `SQM-1` task details.
4. `SQM-2` defect details (with its training-example context visible where practical).
5. Work-item comments and activity/status history.

Before publishing screenshots, remove or hide account email addresses, profile details, private workspace information, and any other sensitive data.

## Current Status and Next Steps

### Practised

- Jira project creation and Kanban setup.
- Task creation, assignment, priority, comments, and status updates.
- Simulated bug creation and defect-life-cycle tracking.
- Requirements-review task description drafting.

### Planned improvements

- Practise JQL queries and save useful filters.
- Build a QA dashboard using relevant Jira gadgets.
- Add more realistic QA tasks and clearly labelled training defects.
- Document additional workflows and project evidence.

Only mark an activity as completed in this README after performing it in the Jira project and capturing the relevant evidence.

## How to Review This Project

1. Review the project overview and scope in this README.
2. Review the Kanban board and the work items `SQM-1` and `SQM-2` in the author's Jira environment, if access is provided separately.
3. Review the screenshots and supporting notes added to this repository.
4. Keep in mind that ShopEase and the defect scenario are simulated learning materials.

## Author

**Fahad Khalil**  
Software Engineering Student | Aspiring SQA Engineer
