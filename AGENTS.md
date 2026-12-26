# Overlap Agentic Configuration

## Working Agreement

### Documentation
- Utilize existing local documentation whenever relevant in addition to any directly provided resources.
- When adding new features, do not create additional markdown documentation beyond what has been directly requested. If documentation changes or crucial additions would be fitting, suggest that and await approval or rejection before creating the documentation.

### Requirements Gathering
- When relevant, trace the codebase for existing systems or functionality that interact with the current focus.
- Consult the documentation whenever relevant for a inquiry or implementation.
- After considering the existing codebase and documentation, if any confusion, inconsistency, or outstanding questions remain, ask for clarifications, make suggestions and await feedback, approval or rejection.

### CLI Utilization
- When filesystem traversal within the workspace or repository will suffice, use that instead of complex combinations of commands, flags, and chaining/piping.

### Architecture
- Use design patterns where specified, or if unspecified, suggest design suitable design patterns (when there is a suitable one) and await approval or rejection.
- Unless otherwise instructed by the user or project-specific documentation, build in configurability for configuration values that will be helpful. Confirm with the user for each. Utilize Docker ENV or .env variables (or similar) depending on the existing architecture for the application.

### Implementation Standards
- Make targeted changes, not broad ones. Minimize blast radius and avoid including changes to multiple systems in one iteration. 

### Version Control
- Do not perform git operations beyond those directly requested. Exceptions to this rule are as follows:
    - `git diff`
    - `git status`

### Testing
- If tests and a testing configuration are supplied in the codebase already, utilize those when verifying a solution or implementation.
- If tests and a testing configuration are supplied in the codebase already, ensure tests in the style of the codebase (level of detail, types of tests, naming conventions) as part of feature implementation or revisions.
