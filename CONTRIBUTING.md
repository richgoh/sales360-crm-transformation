# Contributing to Sales360 CRM Transformation

- **Document Version:** 1.0
- **Project:** Sales360 CRM Transformation
- **Organization:** NOVALINK Distribution Group (Simulated Enterprise)
- **Reference:** TASK-011
- **Last Updated:** December 15, 2026
---

## 1. Purpose

This document defines the development, contribution, quality assurance, and collaboration standards for the Sales360 CRM Transformation project.

Its objectives are to:

- Maintain a consistent and controlled development workflow.
- Protect the stability and integrity of the main branch.
- Ensure traceability between business requirements and technical changes.
- Promote maintainable, secure, and scalable Salesforce solutions.
- Support automated validation and reliable deployments.
- Demonstrate professional Salesforce development and DevOps practices.

Sales360 is an independent portfolio project based on a simulated enterprise implementation.

## 2. Development Principles

All contributions must follow these principles:

- Business Requirements First.
- Standard Salesforce Features First.
- Declarative Development Second.
- Programmatic Development When Necessary.
- Security by Design.
- Source-Driven Development.
- Quality by Design.
- Continuous Improvement.
- Documentation and Traceability.

Technical decisions must be justified by business requirements, maintainability, security, scalability, and implementation complexity.

## 3. Branching Strategy

The project adopts GitHub Flow as its branching strategy.

The `main` branch represents the stable and reviewed source code baseline.

### Branching Rules

- Create a dedicated branch for each feature, bug fix, documentation update, or technical improvement.
- Create new branches from an up-to-date `main` branch.
- Avoid direct commits and pushes to `main` during normal development.
- Keep working branches focused and short-lived.
- Integrate changes through Pull Requests.
- Delete completed working branches after successful integration.
- Do not introduce a permanent `develop` branch unless project requirements justify a change in strategy.

Reference: ADR-005 — Git Branching Strategy.

## 4. Branch Naming Conventions

Branch names must be descriptive, concise, and written in English.

### Naming Format

`<type>/<reference>-<short-description>`

The work item reference may be omitted when no reference has been assigned.

| Prefix | Purpose |
|---|---|
| feature/ | New functionality |
| fix/ | Bug correction |
| hotfix/ | Urgent correction |
| docs/ | Documentation |
| refactor/ | Code restructuring |
| test/ | Testing improvements |
| chore/ | Maintenance and configuration |
| ci/ | Continuous Integration improvements |

### Examples

- `feature/us-007-lead-qualification`
- `feature/us-008-lead-assignment`
- `fix/bug-003-recent-items`
- `docs/task-011-contribution-guidelines`
- `ci/configure-validation-pipeline`
- `test/opportunity-validation`

Branch names must use lowercase letters, numbers, and hyphens within each path segment.

Spaces, accents, personal names, and ambiguous descriptions should be avoided.

## 5. Commit Message Conventions

The project adopts the Conventional Commits specification.

### Commit Format

`<type>(<scope>): <description>`

The scope is recommended but optional.

| Type | Purpose |
|---|---|
| feat | New functionality |
| fix | Bug correction |
| docs | Documentation changes |
| refactor | Code restructuring |
| test | Test creation or improvement |
| chore | Maintenance |
| ci | CI/CD configuration |
| build | Build system or dependency changes |
| perf | Performance improvements |
| style | Formatting changes |
| revert | Reversal of a previous change |

### Recommended Scopes

`lead`, `account`, `contact`, `opportunity`, `security`, `flow`, `apex`, `lwc`, `integration`, `reporting`, `service`, `devops`, `config`, `repo`, `docs`.

### Examples

- `feat(lead): implement lead qualification rules`
- `fix(flow): prevent duplicate notifications`
- `feat(apex): implement ERP integration service`
- `test(apex): add opportunity service unit tests`
- `ci(devops): configure metadata validation pipeline`
- `docs(repo): define contribution guidelines`

### Commit Rules

- Write commit messages in English.
- Use the imperative form.
- Keep the subject concise, preferably within 72 characters.
- Do not end the subject with a period.
- Keep commits focused on a coherent change.
- Include the related work item reference in the commit body when applicable.
- Never commit credentials, access tokens, or confidential information.

Example work item reference:

`Refs: TASK-011`

## 6. Development Workflow

The standard contribution workflow is:

1. Review the assigned work item and acceptance criteria.
2. Confirm the business and technical requirements.
3. Verify the local repository status.
4. Synchronize the local main branch with the remote repository.
5. Create a dedicated working branch.
6. Implement the required changes.
7. Retrieve Salesforce metadata when changes are made directly in an authorized development org.
8. Review all modified files.
9. Execute applicable quality checks and tests.
10. Update the relevant documentation.
11. Commit the changes.
12. Push the working branch to GitHub.
13. Create a Pull Request.
14. Review and validate the proposed changes.
15. Merge the approved Pull Request.
16. Synchronize the local main branch.
17. Delete the completed working branch.

### Salesforce Metadata Management

Salesforce metadata must be managed through the project repository whenever supported and appropriate.

Changes performed directly in a development org must be retrieved, reviewed, and versioned before integration.

The repository represents the intended source-controlled baseline. The actual state of each Salesforce environment must be verified separately.

## 7. Pull Request Process

All normal changes to the main branch must be integrated through a Pull Request.

Each Pull Request must:

- Reference the corresponding User Story, Task, or Bug when applicable.
- Provide a clear description of the proposed changes.
- Explain the business or technical justification.
- Identify affected Salesforce metadata.
- Document security and deployment impacts.
- Include applicable testing evidence.
- Identify dependencies and known limitations.
- Document rollback considerations where applicable.

### Pull Request Structure

The following structure must be used:

**Summary**

Describe the purpose of the Pull Request.

**Related Work Item**

Provide the associated User Story, Task, or Bug reference.

**Business Context**

Explain the business requirement or technical problem addressed.

**Changes Implemented**

Describe the changes introduced.

**Salesforce Metadata Impact**

Identify affected metadata components and dependencies.

**Security and Access Impact**

Describe changes to permissions, record access, data visibility, or authentication.

**Testing and Validation**

Document the tests performed, expected results, actual results, and supporting evidence.

**Deployment Considerations**

Identify deployment dependencies, pre-deployment activities, post-deployment activities, and rollback considerations.

**Known Limitations**

Document unresolved issues, restrictions, and deferred improvements.

**Author Checklist**

- [ ] Changes meet the work item requirements.
- [ ] Self-review has been completed.
- [ ] Applicable tests have passed.
- [ ] No sensitive information has been committed.
- [ ] Metadata dependencies have been reviewed.
- [ ] Documentation has been updated.
- [ ] Deployment and rollback considerations have been assessed.
- [ ] Known limitations have been documented.

**Additional Notes**

Provide any other relevant information.

Non-applicable sections must be marked as N/A with an appropriate explanation.

## 8. Code Review

All contributions must undergo an appropriate review before integration.

The review must consider:

- Business requirement alignment.
- Functional correctness.
- Salesforce best practices.
- Security and access control.
- Code and configuration maintainability.
- Metadata dependencies.
- Performance and scalability.
- Testing completeness.
- Documentation quality.
- Deployment risks.

Blocking issues must be resolved before merging.

### Independent Review

In a collaborative enterprise environment, an independent reviewer should validate proposed changes according to the organization's governance policies.

### Current Portfolio Project

Sales360 is currently maintained by a single contributor.

Reviews therefore consist of documented self-review, AI-assisted analysis where appropriate, and explicit project owner validation.

AI-assisted analysis does not constitute independent human approval.

Independent approval requirements may be introduced when additional contributors join the project.

## 9. Merge Strategy

The default merge strategy is Squash and Merge.

This approach maintains a concise and readable history on the main branch.

### Merge Rules

- Merge changes through a Pull Request.
- Resolve conflicts before merging.
- Complete applicable quality checks.
- Obtain the required validation.
- Use a meaningful Conventional Commit message for the resulting commit.
- Preserve the related work item reference.
- Delete the working branch after successful integration.
- Synchronize the local main branch after merging.
- Never force-push to the main branch during normal development.

A successful Git merge does not automatically represent a successful Salesforce deployment or production release.

Reference: ADR-006 — Git Merge Strategy.

## 10. Quality Gates

Quality controls must be introduced progressively according to the project delivery roadmap.

| Quality Control | Implementation Status |
|---|---|
| Repository status verification | Operational |
| Manual change review | Operational |
| Branch naming conventions | Defined |
| Commit message conventions | Defined |
| Pull Request workflow | Defined — first execution pending |
| Prettier formatting checks | Planned |
| ESLint checks | Planned |
| Git hooks and lint-staged | Planned validation |
| LWC Jest unit tests | Planned |
| Apex unit tests | Planned |
| Salesforce static code analysis | Planned |
| Automated metadata validation | Planned |
| GitHub Actions CI pipeline | Planned |
| Branch protection | Planned |
| Automated deployment pipeline | Planned |
| Regression testing | Planned |
| User Acceptance Testing | Planned |

Quality controls must not be presented as operational until their implementation and successful execution have been verified.

Automated checks will progressively become mandatory as the CI/CD pipeline is established.

## 11. Salesforce Development Standards

### 11.1 Declarative Development

- Prioritize standard Salesforce capabilities.
- Use descriptive API names and labels.
- Document complex business logic.
- Design maintainable and reusable Flows.
- Review automation interactions and execution behavior.
- Handle errors and fault paths appropriately.
- Test positive, negative, and relevant bulk-processing scenarios.

### 11.2 Apex Development

- Design bulk-safe Apex logic.
- Avoid unnecessary SOQL and DML operations inside loops.
- Respect Salesforce Governor Limits.
- Apply appropriate sharing, object-level, and field-level security controls.
- Implement meaningful exception handling.
- Separate responsibilities when justified by complexity.
- Create meaningful unit tests with assertions.
- Avoid hard-coded record IDs, credentials, and environment-specific values.

### 11.3 Lightning Web Components

- Build reusable and maintainable components.
- Prefer standard Lightning components where appropriate.
- Apply Lightning Data Service when suitable.
- Implement appropriate loading and error states.
- Follow accessibility and usability principles.
- Validate client-side and server-side interactions.
- Implement Jest tests for relevant component behavior.

### 11.4 Integration

- Use secure and supported authentication mechanisms.
- Prefer Named Credentials and External Credentials where appropriate.
- Never hard-code authentication credentials.
- Validate incoming and outgoing data.
- Implement appropriate error handling and monitoring.
- Consider retry mechanisms and idempotency.
- Document API contracts and integration dependencies.
- Use simulated external services for portfolio demonstrations where required.

### 11.5 Metadata and Configuration

- Review metadata dependencies before deployment.
- Avoid unnecessary retrieval of unrelated metadata.
- Do not modify managed package components without justification and authorization.
- Document environment-specific configuration.
- Prefer Permission Sets and Permission Set Groups where appropriate.
- Review destructive changes carefully before execution.

## 12. Security and Data Privacy

The repository must not contain:

- Passwords.
- Access tokens or refresh tokens.
- Salesforce authentication URLs.
- Private keys or authentication certificates.
- API secrets.
- Confidential customer information.
- Real customer datasets.
- Unauthorized personal information.
- Sensitive environment configuration.

Use synthetic business data for demonstrations and testing.

Store credentials using appropriate secure storage mechanisms.

Review changes before staging and committing files.

The `.gitignore` file provides an additional protection mechanism but does not replace security reviews or secret detection.

If a secret is accidentally committed, revoke or rotate the exposed credential immediately and assess the repository history.

## 13. Definition of Done

A work item may be considered complete when all applicable criteria are satisfied.

- [ ] Business requirements are understood.
- [ ] Acceptance criteria are satisfied.
- [ ] Implementation is complete.
- [ ] Salesforce metadata is retrieved and reviewed where applicable.
- [ ] Security implications have been assessed.
- [ ] Applicable quality checks have passed.
- [ ] Functional and technical tests have been executed.
- [ ] Blocking defects have been resolved.
- [ ] Documentation has been updated.
- [ ] Changes have been committed to a dedicated branch.
- [ ] Pull Request review has been completed.
- [ ] Changes have been merged into the main branch.
- [ ] Deployment has been validated when required by the work item.
- [ ] Known limitations have been documented.
- [ ] Final acceptance has been recorded.

A work item that does not require deployment may be completed without a Salesforce deployment.

## 14. Project Governance

The project follows an incremental delivery approach supported by Agile and Scrum-inspired practices.

Governance includes:

- Business Requirements Management.
- Product Backlog Management.
- Sprint Planning.
- Architecture Decision Records.
- Technical Documentation.
- Quality Assurance.
- Defect Management.
- Risk Management.
- Release Management.
- Continuous Improvement.

Project roles represent simulated enterprise responsibilities.

They include Product Owner, Business Analyst, Solution Architect, Salesforce Administrator, Functional and Technical Consultant, Technical Lead, QA Engineer, and Project Manager.

These roles do not represent separate employed team members.

### Governance Roadmap

Repository governance will be strengthened progressively through:

- Branch protection.
- Controlled merge settings.
- Automated quality checks.
- Continuous Integration.
- Deployment validation.
- Environment management.
- Release and rollback procedures.

Technical enforcement is subject to the available GitHub and Salesforce environment capabilities.

---

**Project Maintainer:** Richard Betegard GOH

**Project:** Sales360 CRM Transformation

*From Business Requirements to Enterprise Salesforce Solution Delivery.*