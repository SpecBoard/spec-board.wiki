# Projects

Project is the main focus of the application. A project has the following attributes:
- **Base Attributes**:
  - **Key**: Unique identifier of the project.
  - **Name**: Readable name of the project.
  - **Logo**: Logo of the application.

- **Specification**
  - **Goal**: Describe the goal of the project.
  - **Scope**: Defines the scope of the project.
  - **Contributors**: Group of people how actively build and execute the development process.
  - **Stakeholders**: External members of the project.
  - **Requirements**: Detailed list of features, user needs and, technical specification.
  - **Timeline**: A schedule with estimated deadlines and development phases.
  - **Risks**: Risk with its mitigation plan.
  - **Use Cases**: Well-defined documentation about the different use cases. Preferred in gherkin syntax.

Project has following phases:
  - **Planning**: Initial phase of the project. Goal is define objectives, scopes, requirement and risks.
  - **Design**: Develop architectural and technical blueprints for the project.
  - **Development**: Implement project functionality.
  - **Testing**: Ensure the software functions correctly and meets requirements.
  - **Deployment Phase**: Release the software for real-world use.
  - **Maintenance**: Support, update and improve software after release.

## Phases
```mermaid
---
title: Project Phase Flow
---
stateDiagram-v2
  direction LR 

  classDef phase color:#333333
  classDef planning fill:#87CEEB
  classDef design fill:#C8A2C8
  classDef development fill:#98FB98
  classDef testing fill:#FFDAB9
  classDef deployment fill:#FF6347
  classDef maintenance fill:#D3D3D3
  classDef outOfSupport fill:#595959

  [*] --> Planning
  Planning --> Design
  Design --> Development
  Development --> Testing
  Testing --> Deployment
  Deployment --> Maintenance
  Maintenance --> OutOfSupport
  OutOfSupport--> [*]

  class Planning phase planning
  class Design phase design
  class Development phase development
  class Testing phase testing
  class Deployment phase deployment
  class Maintenance phase maintenance
  class OutOfSupport phase maintenance

  OutOfSupport: Out of Support
```