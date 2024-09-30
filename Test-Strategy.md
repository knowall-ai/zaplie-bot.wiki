# Zapp.ie Test Strategy

## Document History

### Review

| Reviewer    | Reviewed Date | Comment |
| ----------- | --------------| ------- |
| Ben Weeks   |                |         |
| Akash Jadhav|                |         |

### Approval

| Approval    | Approval Date | Status | Comment |
| ----------- | --------------| ------ | ------- |
| Ben Weeks   |                |        |         |

## Introduction

### Overview

The Test Strategy document provides a comprehensive overview of the testing approach and scope for this project. It outlines the testing processes, methodologies, constraints, and tools to ensure the quality and reliability of the project deliverables. It serves as a guiding framework for the entire testing phase and aligns the team's efforts with the project's goals and objectives.

### Document Purpose

The purpose of this document is to provide a structured Test Strategy for the project. It outlines the testing approach, methodologies, and scope that will be employed to ensure the quality, reliability, and functionality of the project deliverables. It serves as a framework for communication among team members and stakeholders, guiding efforts towards delivering a high-quality product that meets user requirements and complies with industry standards.

### Key Objectives

The Test Strategy covers the following areas:

- **Testing Guidelines**: Establishes principles for testing activities throughout the project lifecycle.
- **Scope Definition**: Defines specific features to be tested and areas that will not undergo formal testing.
- **Test Types and Techniques**: Lists the test types and techniques for functional, regression, performance, and acceptance testing.
- **Risk Management**: Outlines risk management strategies.
- **Resource Allocation**: Details the personnel, tools, and environments required.
- **Legal and Compliance Considerations**: Addresses legal and regulatory constraints.
- **Testing Artifacts and Deliverables**: Defines deliverables such as test cases and bug reports.
- **Environments and Tools**: Describes the test environments and tools required.
- **Continuous Improvement**: Promotes feedback and lessons learned for future iterations.

## Scope

This section outlines the boundaries of testing activities for the project.

### Testing Scope: Features to be tested

| ID    | Feature |
|-------|---------|
| 83586 | Enabler: Lightning Liquidity (Funding Source) |
| 89508 | React App - Total Zaps Sent Component |
| 89507 | React App - Leaderboard Component |
| 90545 | SSO Authentication |
| 89192 | React App - Rewards carousel component |
| ...   | ...     |

### Testing Scope: Features not to be tested

| ID    | Feature |
|-------|---------|
| 83477 | Enabler: Project Instantiation |
| 83490 | Enabler: Application Lifecycle Management |
| 83517 | Enabler: Technical Solution Design |
| ...   | ...     |

### Configuration Scope

The application will be tested on various devices and browsers, including:

- **Browsers**: Latest Google Chrome, Edge, and Firefox
- **Devices**:
  - Windows 10: Microsoft Surface Laptop
  - iOS 17.6.1: iPhone 13 Pro Max
  - Android 14: Samsung Galaxy A55

## Types of Testing

### Scope Decisions

| Test Types                 | Scope   | Responsibility        | Notes                         |
|----------------------------|---------|-----------------------|-------------------------------|
| Requirements Testing        | Yes     | Prepper               |                               |
| Design Testing              | Limited | Technical Team Lead   |                               |
| Manual Functional Testing   | Yes     | Test Engineer         |                               |
| Regression Testing          | Yes     | Test Engineer         |                               |
| Security Testing            | Limited | Test Engineer         |                               |
| Code Quality Testing        | Yes     | Technical Team Lead   |                               |
| Automated Functional Testing| No      |                       |                               |
| Automated UI Testing        | No      |                       |                               |
| ...                        | ...     | ...                   | ...                           |

## Regression Testing Matrix

| Feature ID | Feature Title                   | Dependent Feature                   |
|------------|----------------------------------|-------------------------------------|
| 89508      | React App - Total Zaps Sent      | React App - Leaderboard Component   |
| 89507      | React App - Leaderboard Component| React App - Total Zaps Sent         |
| 90545      | SSO Authentication              |                                     |
| ...        | ...                              | ...                                 |

## Testing Schedule

| Session           | Date             | Persons      | Features |
|-------------------|------------------|--------------|----------|
| UAT session I.     | 25th September   | Ben Weeks    | Feature 90545: SSO Authentication |
| UAT session II.    | 2nd October      | Ben Weeks    | Feature 89981: React App - Wallet - Transaction History |

## Constraints and Rules

### Project Constraints

- **Time Constraints**: Testing will follow the project's sprint iterations.
- **Cost Constraints**: Testing will be executed within the defined budget.

### Test Coverage

All backlog items will be covered, and test cases will be traced to ensure comprehensive coverage.

## QA Process

### Roles and Responsibilities

| Role                 | Inputs from Test Engineer | Output for Test Engineer |
|----------------------|---------------------------|--------------------------|
| Product Owner        | Test Strategy              | Testing Constraints       |
| Stakeholders         | Test Strategy              | Bugs, Enhancements        |
| Client Testers       | Test Strategy, Test Plan   | Bugs, Enhancements        |
| ...                  | ...                        | ...                      |

### Deliverables

- **Test Strategy**: This document
- **Test Plans**: Per iteration
- **Test Cases**: In Azure DevOps
- **Acceptance Criteria**:
  - Resolution of all critical/major issues before release
  - 75% of minor bugs resolved
  - 25% of cosmetic bugs fixed

## Environments

| Type         | Scope   | Domain  | Quantity | Description |
|--------------|---------|---------|----------|-------------|
| Engineering  | Yes     | Eir Evo | 1        | Development environment |
| Test         | Yes     | Eir Evo | 1        | Testing environment     |
| Production   | Yes     | Eir Evo | 1        | Live environment        |

## Supplemental

### Test Accounts

| Account                        | Role/Persona | Environment | Domain   | Notes               |
|---------------------------------|--------------|-------------|----------|---------------------|
| edit.weeks@evrosdemo.onmicrosoft.com | Teammate      | Test        | Eir Evo  | Test Engineer account|

### CI/CD

CI/CD pipelines will be used for deployments to test environments. Service accounts will not be used for testing.

## Tools

- **Azure DevOps**: Test management and execution tracking.

## Risks

| ID    | Title                                       | Description                             | Mitigation                              |
|-------|---------------------------------------------|-----------------------------------------|-----------------------------------------|
| 90564 | HR or Accounts may put blockers on Zapp.ie  | HR or Accounts blockers                 | Start conversation with HR accounts     |
| 90882 | API endpoint may not return required data   | Looping through multiple endpoints      | Accept performance hit, raise issue     |

## Acceptance Testing

Acceptance Testing involves the client and Test Engineer working together to verify the solution's readiness for production. The process includes iterative deployments and collaborative testing with domain experts from the client's organization.

## Pull Request Review Testing

Pull requests are used for code quality testing, allowing collaborative code reviews to maintain high standards of readability, maintainability, and performance.

## Pull Request Review Testing

A Pull Request (PR) review testing is a critical step in the development process where changes are carefully examined before they are merged into the main codebase. During a PR review, we check for bugs, enhancements, readability, performance, and alignment with project requirements. The key aspects of the PR testing include:

- **Code Review and Validation**: Focus on reviewing the code quality and validating its functionality.
- **Code Quality Assurance**: Ensures the code meets required standards.
- **PR Validation**: Involves checking correctness, style, and adherence to project requirements.
- **Merge Readiness Review**: Ensures that a PR is ready to be merged into the main branch after all necessary checks.
- **Peer Review and Verification**: Collaborative review of code and verification through testing.

## QA Model

### Artifacts Overview

| Artifact      | Approach                                      |
| ------------- | --------------------------------------------- |
| Test Plan     | Created per iteration                         |
| Test Suites   | Created inside test plans                     |
| Test Cases    | Linked to user stories                        |
| Shared Steps  | Applied to test cases with repetitive steps   |
| Test Parameters | Used as test data                           |
| Test Runs     | Test executions                               |
| Bugs          | Linked to user stories                        |
| Enhancements  | Linked to user stories                        |

### Tags

The following DevOps tags will be used to classify items for the testing process:

| Tag            | Apply to               | Description                                                    |
| -------------- | ---------------------- | -------------------------------------------------------------- |
| UI             | Bug or Enhancement     | Identifies issues or enhancements related to the user interface.|
| Data           | Bug or Enhancement     | Issues or enhancements related to data handling or validation.  |
| Functionality  | Bug or Enhancement     | Core functionality-related issues or enhancements.              |
| Performance    | Bug or Enhancement     | Highlights performance-related issues or improvements.          |
| Compatibility  | Bug or Enhancement     | Issues or enhancements related to compatibility with devices or browsers. |
| Security       | Bug or Enhancement     | Security vulnerabilities or measures.                           |
| Documentation  | Bug or Enhancement     | Issues or enhancements related to documentation.                |
| Localization   | Bug or Enhancement     | Localization or internationalization aspects.                   |
| Integration    | Bug or Enhancement     | Issues or enhancements related to integrating with external systems.|
| Accessibility  | Bug or Enhancement     | Enhancements related to accessibility.                          |
| Acceptance Testing | Bug or Enhancement | Raised by the client during Acceptance Testing.                 |
| Priority Override | Bug or Enhancement  | Allows the client to prioritize up to three issues per sprint.  |

### Bugs vs Enhancements vs Features

- **Bug**: A defect that causes a user story to fail its acceptance criteria and must be addressed before release.
- **Enhancement**: An improvement that does not cause failure but enhances functionality, user experience, or performance.
- **Feature**: New functionalities or significant improvements, typically represented as a set of user stories.

### Bugs and Enhancements Model

- **Tracking Rules**: Bugs or enhancements are linked to user stories. Issues must include steps to reproduce and screen captures when applicable.
- **Priority Override**: Clients can flag up to three bugs or enhancements per sprint as critical or major, ensuring these items are prioritized.

### Management

Bugs and enhancements are tracked and managed according to the following guidelines:

- **Bug/Enhancement Analysis**: Test Engineers and Preppers review bugs and enhancements to understand symptoms and diagnose root causes.
- **Work Estimation**: Time is allocated for fixing bugs or implementing enhancements.
- **Severity Designation**: Determined by the Test Engineer based on the impact of the issue.
- **Sprint Assignment**: Bugs and enhancements are assigned to the relevant sprint.
- **Engineer Assignment**: Engineers are assigned to fix specific issues, with Test Engineers responsible for verification and closure.

### Lifecycle

1. **New**: A bug or enhancement is created and assigned to the appropriate engineer or Test Engineer.
2. **Active**: Work on the issue begins.
3. **Resolved**: The engineer resolves the issue and tests it to confirm.
4. **Closed**: The Test Engineer verifies the fix and closes the issue.

### Closing Reasons

- **Fixed**: The bug is fixed.
- **Deferred**: Fix is postponed until the next release.
- **Duplicate**: The issue was previously reported.
- **As Designed**: The feature works as intended.
- **Cannot Reproduce**: The issue could not be reproduced.
- **Obsolete**: The feature is no longer in the product.

### Bug Severity Qualification

| Severity | Description                                                                 |
| -------- | --------------------------------------------------------------------------- |
| Critical | Complete shutdown of the process or application; nothing can proceed further.|
| Major    | Affects key functionality; application is not behaving as required.          |
| Minor    | A minor function does not behave as expected.                                |
| Cosmetic | Related to the UI, such as a typo or color inconsistency.                    |

## Test Plan Composition

The Test Plan is structured using the following approaches:

- **Iteration-based**: Organized around project sprints.
- **Area-based**: Categorized by different areas or modules of the application.
- **Composed by Test Suites**: Features are grouped into test suites with specific test cases.
- **Backlog-based**: Test suites align with backlog items to ensure thorough testing of features.

## Environments

The environments section focuses on the setup and configuration of project environments:

| Type         | Scope  | Domain  | Quantity | Description                                    |
| ------------ | ------ | ------- | -------- | ---------------------------------------------- |
| Engineering  | Yes    | Eir Evo | 1        | Initial development and coding environment.     |
| Test         | Yes    | Eir Evo | 1        | Dedicated to testing the solution.              |
| Production   | Yes    | Eir Evo | 1        | Live environment where the final solution runs. |

## Supplemental

### Test Accounts

| Account                              | Role/Persona  | Environment | Domain  | Notes                          |
| ------------------------------------- | ------------- | ----------- | ------- | ------------------------------ |
| edit.weeks@evrosdemo.onmicrosoft.com  | Teammate      | Test        | Eir Evo | Test Engineer account           |
| ajadhav@evrosdemo.onmicrosoft.com     | System Admin  | Test        | Eir Evo | Tech-Lead                       |
| edit.weeks@evrosdemo.onmicrosoft.com  | Teammate      | Production  | Client  | Test Engineer and Tech Lead     |

### Client Testers

| Name        | Role (Persona) | Notes                          |
| ----------- | -------------- | ------------------------------ |
| Ben Weeks   | Teammate, Admin | Ben will perform end-user testing in the UAT environment. |

### CI/CD

The solution will be deployed to test environments using a DevOps CI/CD pipeline. Separate service accounts will be used for deployment, not testing.

## Tools

| Tool        | Scope             | Scenario                     |
| ----------- | ----------------- | ---------------------------- |
| Azure DevOps| Test management   | Execution and tracking        |

## Risks

| ID    | Title                                             | Description                             | Mitigation                               |
|-------|---------------------------------------------------|-----------------------------------------|------------------------------------------|


## Issues

| ID     | Title                                             | Description                                                        | Mitigation                                   |
|--------|---------------------------------------------------|--------------------------------------------------------------------|----------------------------------------------|
| 90948  | Edi is over capacity on testing                   | Edi is over capacity on testing                                    | Assign testing tasks to Anton and Natalia B  |
| 90953  | Developers are not raising their own enhancements | Developers should propose feature improvements                     | Lead devs to log improvements, automate testing |
| 91574  | Too many Critical and Major items are open        | Excessive critical and major issues remain unresolved               | Focus on resolving critical/major items      |

## Conclusion

The test strategy laid out in this document provides the framework for thorough, efficient, and well-structured testing activities. This document ensures that all stakeholders are aligned on testing efforts, risk management, and resource allocation to deliver a high-quality solution. Continuous collaboration, communication, and iteration will drive improvement and ensure the success of this project.

