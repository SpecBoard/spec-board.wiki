# Product

Project is the main focus of the application. A project has the following attributes:
- **Base Attributes**:
  - **Key**: Unique identifier of the project.
  - **Name**: Readable name of the project.
  - **Logo**: Logo of the application.

- **Attributes**
  - **Goal**: Describe the goal of the project.
  - **Scope**: Defines the scope of the project.
  - **Contributors**: Group of people how actively build and execute the development process.
  - **Stakeholders**: External members of the project.
  - **Features**: Detailed list of features, user needs and, technical specification.
  - **Timeline**: A schedule with estimated deadlines and development phases.
  - **Risks**: Risk with its mitigation plan.
  - **Versions**: Used for tracking the different releases. Also can be used for planning contains of the next release.


Project has following phases:
  - **Planning**: Initial phase of the project. Goal is define objectives, scopes, requirement and risks.
  - **Design**: Develop architectural and technical blueprints for the project.
  - **Development**: Implement project functionality.
  - **Testing**: Ensure the software functions correctly and meets requirements.
  - **Deployment Phase**: Release the software for real-world use.
  - **Maintenance**: Support, update and improve software after release.

## Contributors
Contributors are the users who are built the application. All of the contributor must have role. A contributor can have the following roles:
  - **Product Owner**: Main contributor, who is responsible for the project.
  - **Developer**: Developer of the project. Responsible for technical decisions.
  - **Tester**: Tester of the project.
  - **Architect**: Tester of the project.

A project can have multiple contributes with the same role. One user can have multiple roles.
Next to the role extra information also can be written about the contributor.

## Stakeholders
Stakeholders are the external users who are interested in the projects. A stakeholder can have a role. The following roles are available:
  - **Business Analyst**: 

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

## :large_blue_circle: Planning Phase
Initialize phase of the project. In this phase the following attributes needs to be defined:
  - **Goal**
  - **Scope**
  - **Contributors**
  - **Stakeholders**
  - **Requirements**
  - **Timeline**
  - **Risks**

Besides the attributes above the first feature set of the first version needs to planned.

If every attributes is defined and accepted by the members, the project can be moved to the design phase.

## :purple_circle: Design Phase

## :green_circle: Development Phase

## :orange_circle: Testing Phase

## :red_circle: Deployment Phase

## :white_circle: Maintenance Phase

## :black_circle: Out of Support Phase