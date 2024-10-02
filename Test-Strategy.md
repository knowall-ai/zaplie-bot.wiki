# Zapp.ie Test Strategy

## Document History

### Review

| Reviewer    | Reviewed Date | Comment |
| ----------- | --------------| ------- |
| Ben Weeks   | 1st October 2024            |         |
| Akash Jadhav|                |         |

### Approval

| Approval    | Approval Date | Status | Comment |
| ----------- | --------------| ------ | ------- |
| Ben Weeks   | Pending              |        |         |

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

This section of the Test Strategy outlines the extent and boundaries of the testing activities to be conducted for the project. It defines what aspects of the product will be tested, as well as what falls outside the testing scope. This section ensures that all stakeholders have a clear understanding of the areas covered and the limitations of the testing process.

By clearly defining the testing scope, this section ensures that the testing efforts are focused on the critical functionalities of the product while providing transparency on areas that are not part of the formal testing process. This helps streamline the testing process and allows stakeholders to align their expectations accordingly.

### Testing Scope: Features to be tested

The following features will be thoroughly tested to ensure their functionality, reliability, and compliance with defined requirements:

| ID    | Feature                                       |
|-------|-----------------------------------------------|
| 83586 | Enabler: Lightning Liquidity (Funding Source) |
| 89508 | React App - Total Zaps Sent Component         |
| 89507 | React App - Leaderboard Component             |
| 90545 | SSO Authentication                           |
| 89192 | React App - Rewards Carousel Component        |
| 89522 | React App - Admin - LNBits Settings           |
| 89551 | React App - Admin - Permissions               |
| 89525 | React App - Allowance Component               |
| 89982 | React App - Wallet - Send & Receive Payment   |
| 89981 | React App - Wallet - Transaction History      |
| 83588 | Bot - Notification - Zap Received             |
| 83562 | Bot - Send Zap Pop-Up                         |
| 89513 | LNBits Extension - Allowance Schedule         |

### Testing Scope: Features not to be tested

The following aspects fall outside the testing scope and will not be subject to formal testing (primarily as these Features are enablers rather than functional features):

| ID    | Feature                                    |
|-------|--------------------------------------------|
| 83477 | Enabler: Project Instantiation             |
| 83490 | Enabler: Application Lifecycle Management  |
| 83517 | Enabler: Technical Solution Design         |
| 83500 | Enabler: Test Strategy                     |
| 83586 | Enabler: Lightning Liquidity (Funding Source) |
| 83584 | Enabler: LNBits Setup                      |

### Configuration Scope

The application is executed for Evo Labs team. Main user interface – browser (latest Google Chrome, Edge and Firefox), standard office equipment configuration, also IOS and Android devices.

### Devices

The following devices will be used for testing:

| Operating System | Hardware               | Browsers       |
|------------------|------------------------|----------------|
| Windows 11       |                         | Google Chrome  |

For avoidance of doubt, the solution will not be tested on mobile devices and is intended for desktop use in this release.

## Types of Testing

### Scope Decisions

| Test Types                    | Scope   | Responsibility        | Notes                       |
|-------------------------------|---------|-----------------------|-----------------------------|
| Requirements Testing           | Yes     | Prepper               |                             |
| Design Testing                 | Limited | Technical Team Lead   |                             |
| Manual Functional Testing      | Yes     | Test Engineer         |                             |
| Regression Testing             | Yes     | Test Engineer         |                             |
| Security Testing               | Limited | Test Engineer         |                             |
| Code Quality Testing           | Yes     | Technical Team Lead   |                             |
| Automated Functional Testing   | No      |                       |                             |
| Automated UI Testing           | No      |                       |                             |
| Automated Unit Testing         | No      |                       |                             |
| Integration Testing            | No      |                       |                             |
| Deployment Testing             | Yes     | Technical Team Lead   |                             |
| Performance Testing            | Limited | Test Engineer         | Test basic performance issues|
| Load Testing                   | No      |                       | Expected standard platform behavior |
| Stress Testing                 | No      |                       | Expected standard platform behavior |
| UI/UX Testing                  | Yes     | Test Engineer         |                             |
| Chaos Monkey Testing           | No      | Test Engineer         |                             |
| Acceptance Testing             | Yes     | Client                |                             |
| Pull Request Review Testing    | Yes     | Test Engineer         |                             |

### Requirements Testing

Requirements Testing should be executed by the Prepper and Technical Team Lead with the Test Engineer:

- Check the standard alignment (if applied)
- Test requirements quality (verify requirements backlog)
- Test traceability between system requirements and business requirements
- Test traceability between user stories and automated business process

### Design Testing

A single Design review will be performed once per project and should cover key design risks. The Design Testing should be executed by one or several external Architect and Consultants and cover:

- Verify used components (React Apps, LNbits, Power Automate, Azure, etc.) – their necessity, review alternatives and architecture decisions that prove the correct selection. 
- Verify licensing requirements for the solution. 
- Verify integration schema (master data systems, formats, security implications)

### Manual Functional Testing

Manual Functional Testing is conducted by the Test Engineer with the following approach:

- Test Plan and Test Cases: Manual testing is performed according to the Test Plan, encompassing the Test Cases specified within it.
- Test Case Definitions and Checklist: QA combines unique Test Case Definitions with a Checklist for standard test activities, ensuring comprehensive test coverage.
- Constant Case Actualization: Test cases are regularly updated, ensuring all manual steps are aligned with the latest system deviations and support requirements, ensuring that all test cases remain accurate and up to date.
- Test Execution on Completed User Stories: Tests are executed on completed User Stories, tracking the progress using Test Points to mark completed testing activities.
- Re-Testing for Reopened Issues: If a developer reopens a bug or enhancement, Test engineers must re-test the related Test Cases to validate the fixes or changes.
- Problem Reporting: Any issues discovered during testing are documented and linked to relevant Bugs or Enhancements for proper tracking and resolution.

### Regression Testing

Regression tests will be performed by the Test Engineer to ensure that any new changes or updates to the system do not negatively impact existing functionalities. The regression testing process includes:

- Reusing existing test material to validate the system against known test cases and scenarios.
- Extensively automating functional regression tests (where applicable) to efficiently validate repetitive test cases.
- Including regression testing as part of the next test plan, with a specific test suite dedicated to highlighting regression tests.

The regression testing needs will be determined based on several factors, including:

- Test case bug statistics, such as the number of bugs and reopened issues, to identify areas that may require additional scrutiny.
- Checking test cases against related platform thresholds or throttles, such as security and size limits, to ensure compliance.
- Addressing any specific risks associated with the User Story or Feature being developed.
- Taking into consideration known platform stability issues (known issues) that could impact the application.
- Considering the priority and severity of test cases to prioritize critical areas during regression testing.
- Factoring in decisions made by the Product Owner regarding features and changes.

By conducting regression testing, the project ensures that updates and enhancements are implemented without introducing unintended consequences to the existing functionality, maintaining the overall quality and stability of the system. 

### Security Testing

Security testing will be performed by the Test Engineer to confirm that each role has the appropriate and correct access levels. Security testing is aimed at identifying and verifying the effectiveness of security control. It is essential to ensure that applications and data are protected from unauthorized access, data breaches, and other potential security risks. The testing process includes:

Role-based access control is properly implemented:

- Verify that different roles (e.g., administrators, users, guests) have assigned specific access rights based on their responsibilities and privileges.
- Ensure that only authorized users can access certain functionalities or data within the application.

Data access restrictions are enforced:

- Confirm that users can only access the data they are authorized to view, edit, or delete based on their roles and permissions.

It should be noted that an assumption is made that Microsoft will have performed extensive security testing of the platform, and that is therefore out of the scope of our testing, and as such our testing will focus on users’ roles and permissions.

## Regression Testing Matrix

The following table provides an overview of features and their dependent features to guide regression testing.

| Feature ID | Feature Title                        | Dependent Feature(s)                       |
|------------|--------------------------------------|--------------------------------------------|
| 89508      | React App - Total Zaps Sent Component| React App - Leaderboard Component, React App - Wallet - Send & Receive Payment |
| 89507      | React App - Leaderboard Component    | React App - Total Zaps Sent Component, React App - Wallet - Send & Receive Payment |
| 90545      | SSO Authentication                   |                                            |
| 89192      | React App - Rewards Carousel Component| React App - Leaderboard Component, React App - Total Zaps Sent Component |
| 89522      | React App - Admin - LNBits Settings  | React App - Admin - Permissions             |
| 89551      | React App - Admin - Permissions      | React App - Admin - LNBits Settings         |
| 89525      | React App - Allowance Component      | React App - Leaderboard Component, React App - Total Zaps Sent Component, React App - Wallet - Send & Receive Payment |
| 89982      | React App - Wallet - Send & Receive Payment | React App - Leaderboard Component, React App - Total Zaps Sent Component |
| 89981      | React App - Wallet - Transaction History | React App - Leaderboard Component, React App - Total Zaps Sent Component, React App - Wallet - Send & Receive Payment |
| 83588      | Bot - Notification - Zap Received    | React App - Leaderboard Component, React App - Total Zaps Sent Component, React App - Wallet - Send & Receive Payment |
| 83562      | Bot - Send Zap Pop-Up                | React App - Leaderboard Component, React App - Total Zaps Sent Component |
| 89513      | LNBits Extension - Allowance Schedule| React App - Allowance Component             |

## Testing Schedule

| Session           | Date             | Persons      | Features |
|-------------------|------------------|--------------|----------|
| UAT session I.     | 25th September   | Ben Weeks    | Feature 90545: SSO Authentication |
| UAT session II.    | 2nd October      | Ben Weeks    | Feature 89981: React App - Wallet - Transaction History |
| UAT session III.    | 3rd October      | Ben Weeks    | Feature XXXX: Send & Receive <br> Feature XXXX: LNbits Allowance Extension |

## Constraints and Rules

### Project Constraints

- **Time Constraints**: Testing will follow the project's sprint iterations.
- **Cost Constraints**: Testing will be executed within the defined budget.

### Test Coverage

All backlog items will be covered, and test cases will be traced to ensure comprehensive coverage.

## QA Process

### Roles and Responsibilities

| Role                        | Inputs from Test Engineer        | Output for Test Engineer                |
|-----------------------------|----------------------------------|-----------------------------------------|
| Product Owner               | Test Strategy                    | Testing Constraints, Priorities         |
| Stakeholders                | Test Strategy                    | Bugs, Enhancements, Requirements Clarification |
| Client Testers              | Test Strategy, Test Plan         | Bugs, Enhancements                      |
| Project Manager / Scrum Master | Test Strategy, Estimation, Test Plan, Backlog | Testing Constraints, Priorities, Resource Allocation |
| Business Analyst            | Test Strategy                    | Stakeholders Profiles, Business Process, Business Cases, Business Requirements |
| Architect                   | Test Strategy                    | Environment Specification               |
| Functional Consultant       | Test Strategy                    | Detailed Solution Design, Fit & Gap Analysis |
| Developer                   | Test Strategy, Bugs, Enhancements| Resolutions                             |
| DevOps Engineer             | Test Strategy                    | Release Pipeline, Accounts              |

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
| Engineering  | Yes     | Eir Evo | 1        | Individual sandboxes |
| Test         | Yes     | Eir Evo | 1        | Testing environment     |
| Production   | Yes     | Eir Evo | 1        | Live environment        |

## Supplemental

### Test Accounts

| Account                        | Role/Persona | Environment | Domain   | Notes               |
|---------------------------------|--------------|-------------|----------|---------------------|
|  | Teammate      | Test        | Eir Evo  | Test Engineer account|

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
|  | Teammate      | Test        | Eir Evo | Test Engineer account           |
|      | System Admin  | Test        | Eir Evo | Tech-Lead                       |
|  | Teammate      | Production  | Client  | Test Engineer and Tech Lead     |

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

