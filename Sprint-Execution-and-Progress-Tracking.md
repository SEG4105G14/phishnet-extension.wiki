# Sprint Execution and Progress Tracking

## Sprint Goal
Enhance the PhishNet extension's user interface, implement a robust notification system, and ensure high-quality standards through comprehensive testing and linting.

## Sprint Tasks and Assignments

| **User Story**              | **Task**                              | **Assigned To**         | **Story Points** |
|-----------------------------|---------------------------------------|------------------------|------------------|
| **Notification System (SEG-20)** | Total Story Points: 4               |                        |                  |
|                             | 1. Implement Notification Triggers    | Hagar Ashton           | 1                |
|                             | 2. Design Notification Popup          | Hagar Ashton           | 1                |
|                             | 3. Test Non-Intrusiveness             | Moreau Raymond         | 1                |
|                             | 4. Verify Consistent Display          | Moreau Raymond         | 1                |
| **UI Enhancements (SEG-5)** | Total Story Points: 3                |                        |                  |
|                             | 1. Layout Design                      | Sinha Arunav           | 1                |
|                             | 2. Color Coding Implementation        | Andreev Daniel         | 1                |
|                             | 3. Style Updates (Buttons, Fonts)     | Sinha Arunav           | 1                |
| **Unit Test API (SEG-6)**   | Total Story Points: 3                |                        |                  |
|                             | 1. Write Test Cases                   | Sanchez Garcia Juan Pablo | 1             |
|                             | 2. Automate Tests in CI/CD            | Sanchez Garcia Juan Pablo | 1             |
|                             | 3. Review and Debug                   | Sanchez Garcia Juan Pablo | 1             |
| **Unit Test UI (SEG-22)**   | Total Story Points: 3                |                        |                  |
|                             | 1. Test Key Components                | Moreau Raymond         | 1                |
|                             | 2. Interaction Testing                | Moreau Raymond         | 1                |
|                             | 3. Pass/Fail Verification             | Moreau Raymond         | 1                |
| **Basic Linting (SEG-19)**  | Total Story Points: 2                |                        |                  |
|                             | 1. Configure ESLint                   | Sanchez Garcia Juan Pablo | 1             |
|                             | 2. Setup Pre-Commit Hook              | Sanchez Garcia Juan Pablo | 1             |

## Task Progress Tracking
Tasks are managed in JIRA with statuses "To Do," "In Progress," and "Done," updated daily to reflect real-time progress.

## Effort Estimates
Tasks are estimated in story points, with each story having a total point count to guide the team.

## Burndown Chart
A burndown chart visualizes task completion and remaining effort, reviewed daily to identify potential issues.

## Daily Stand-Up Summaries

### Day 2
- **Moreau Raymond**: Began testing non-intrusiveness of notifications; encountered minor UI inconsistencies. Plan: Debug with Hagar Ashton.
- **Hagar Ashton**: Completed initial layout design for UI enhancements. Plan: Begin implementing color coding.
- **Sanchez Garcia Juan Pablo**: Set up initial ESLint configuration. No blockers.

### Day 4
- **Moreau Raymond**: Verified UI component tests and debugged notification inconsistencies. Plan: Complete interaction testing.
- **Sinha Arunav**: Addressed feedback on UI design. Blocker: Awaiting design approval from Daniel Andreev.
- **Sanchez Garcia Juan Pablo**: Configured CI/CD pipeline for automated tests. Plan: Finalize pre-commit hooks.

## Dependencies and Blockers
- **Notification System**: Dependent on API stability; Hagar Ashton waiting on integration verification.
- **UI Enhancements**: Awaiting design approval from Product Owner, Daniel Andreev.
- **Unit Tests**: Dependent on feature readiness; blockers escalated to Scrum Master, Sinha Arunav.

## Acceptance Criteria Verification
- **Notification System**: Verified by Moreau Raymond, ensuring alerts are dismissible and correctly displayed.
- **UI Enhancements**: Checked by Sinha Arunav and Daniel Andreev for color and style compliance.
- **Unit Tests**: Automated and manually verified by Sanchez Garcia Juan Pablo.
- **Linting**: Validated by Sanchez Garcia Juan Pablo through pre-commit hook testing.

## Sprint Review and Retrospective Preparation
- **Completed Tasks**: Showcase progress with screenshots and a demo during the sprint review.
- **Outstanding Work**: Identify any remaining tasks and discuss mitigation.
- **Lessons Learned**: Evaluate task estimation accuracy, communication efficiency, and areas for improvement.
- **Improvement Plan**: Propose strategies for better dependency management and proactive problem-solving.

## Stakeholder Feedback and Approval
- **Review Plan**: Conduct a demo for Daniel Andreev and other stakeholders.
- **Feedback Collection**: Address comments and adjust deliverables as necessary.
- **Approval**: Obtain stakeholder sign-off on completed features and document feedback.
