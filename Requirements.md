# Product

Product is the main focus of the application. A product has the following attributes:
- **Base Attributes**:
  - **Key**: Unique identifier of the product.
  - **Name**: Readable name of the product.
  - **Logo**: Logo of the application.

- **Attributes**
  - **Goal**: Describe the goal of the product.
  - **Scope**: Defines the scope of the product.
  - **Contributors**: Group of people how actively build and execute the development process.
  - **Stakeholders**: External members of the product.
  - **Features**: Detailed list of features, user needs and, technical specification.
  - **Risks**: Risk with its mitigation plan.
  - **Versions**: Used for tracking the different releases. Also can be used for planning contains of the next release.

Product has following stages:
  - **Active**: The product is actively supported, maintained and developed.
  - **End of Life**: The product is not supported anymore.

Initiale release is created when the product is created.

## Contributors
Contributors are the users who are built the application. All of the contributor must have role. A contributor can have the following roles:
  - **Product Owner**: Main contributor, who is responsible for the product.
  - **Developer**: Developer of the product. Responsible for technical decisions.
  - **QA Engineer**: Tester of the product.
  - **Architect**: Tester of the product.

A product can have multiple contributes with the same role. One user can have multiple roles.
Next to the role extra information also can be written about the contributor.

## Stakeholders
Stakeholders are the external users who are interested in the products. A stakeholder can have a role. The following roles are available:
  - **Business Analyst**
  - **End User**
  - **Customer**

## Releases
Releases describe the milestones where the application is released. Release has the following attributes:
  - **Phase**: Current phase of the release.
  - **Scope**: Scope of the release. Contains features, bugs, improvments and changes.
  - **Number**: Generated automatically according to semver or defined manually.
  - **Versions**: Including, test versions, release candidates for testing purposes and final version.

A release has following phases:
  - **Planning**: Initial phase of the product. Goal is define objectives, scopes, requirement and risks.
  - **Design**: Develop architectural and technical blueprints for the product.
  - **Development**: Implement product functionality.
  - **Testing**: Ensure the software functions correctly and meets requirements.
  - **Deployment Phase**: Release the software for real-world use.
  - **Maintenance**: Support, update and improve software after release.
  - **End of Life**: Ouf of support.

A stakeholder can be defined as approver for different attributes in different product phases.
Also extra information can be assign to a stakeholder.

## Phases
```mermaid
---
title: Release Phase Flow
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
Initialize phase of the product. In this phase the following attributes needs to be defined:
  - **Goal**
  - **Scope**
  - **Contributors**
  - **Stakeholders**
  - **Requirements**
  - **Timeline**
  - **Risks**

Besides the attributes above the first feature set of the first version needs to planned.

If every attributes is defined and accepted by the defined contributors and stakeholders, the product can be moved to the design phase.

## :purple_circle: Design Phase
In the design phase the following attributes needs to be defined:
  - **Requirements**: Finalizing the requirement via refinements. Clarify the questions.
  - **Use Cases**: Use cases must be defined and clearifed.
  - **Architecture**: Arhitecture must be designed and validated.

In design phase the developers can initiate refinement sessions to talk about the requirements and understand those. Also developers are capable to add questions to the requirements. That questions must be clairifed before the product goes to development phase.

The requirements and use cases must be accepted by the Product Owner, Developers and QA Engineers.

The dependency between the features needs to identified.

> [!NOTE]
> Improvment Possibilites:
>   - Integrate example mapping technic
>   - Integrate issue trackers (e.g. JIRA, Azure Devops...)

## :green_circle: Development Phase
The progress of the development is tracked by the features. A development is ready if every feature has been implemented.

## :orange_circle: Testing Phase
Following tests can be scheduled:
  - **Functional Tests**: Text executed according to use cases.
  - **UAT Tests** : Test executed by key users.

UAT tests can be prerequests of a deployment. UAT tests are scheduled by the Product Owner.

## :red_circle: Deployment Phase
Deployment can be scheduled by the Product Owner. UAT tests can be prerequestis of a deployment.
A deployment is always running in a environment. The environment needs to be defined before the deployment.

## :white_circle: Maintenance Phase


## :black_circle: Out of Support Phase

## Version
