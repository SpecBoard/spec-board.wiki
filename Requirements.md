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
  - **Non-Functional Requirements**: Non functional related requirements. (e.g. response times...)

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

A stakeholder can be defined as approver for different attributes in different product phases.
Also extra information can be assign to a stakeholder.

## Releases
Releases describe the milestones where the application is released. Release has the following attributes:
  - **Phase**: Current phase of the release.
  - **Name**: Name of the release to be identified later.
  - **Objective**: Decription about the release content or goals.
  - **Scope**: Scope of the release. Contains features, bugs, improvments and changes.
  - **Versions**: Including, test versions, release candidates for testing purposes and stable versions.

A release has following phases:
  - **Planning**: Initial phase of the product. Goal is define objectives, scopes, requirement and risks.
  - **Design**: Develop architectural and technical blueprints for the product.
  - **Development**: Implement product functionality.
  - **Testing**: Ensure the software functions correctly and meets requirements.
  - **Deployment Phase**: Release the software for real-world use.
  - **Maintenance**: Support, update and improve software after release.
  - **End of Life**: Ouf of support.
  - 
### Phases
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

If new feature is added to the release after development phase the release automatically goes back to design phase.

#### :large_blue_circle: Planning Phase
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

#### :purple_circle: Design Phase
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

#### :green_circle: Development Phase
The progress of the development is tracked by the features. A development is ready if every feature has been implemented.

#### :orange_circle: Testing Phase
Following tests can be scheduled:
  - **Functional Tests**: Text executed according to use cases.
  - **UAT Tests** : Test executed by key users.

UAT tests can be prerequests of a deployment. UAT tests are scheduled by the Product Owner.

#### :red_circle: Delivery Phase
Delivering the product. It could mean deployment or distribution. The delivery phase is done if the followings are provided:
  - **Executable Files/Installers**
  - **License** (optional)
  - **Installation Guide**
  - **User Documentations**

#### :white_circle: Maintenance Phase
Tracking the bugs and hotfix versions.

#### :black_circle: End of Life Phase
The release has not been supported anymore. New hotfixes won't be delivered.

### Versions
Versions are releated to releases. A release can have multiple version. Versions has different attributes:
  - **Type**:
    - **Prerelease**: Version in middle of development for testing purposes. Prerelease marked with suffix (e.g. alpha, beta...)
    - **Release Candidate**: Version for stabilising the release. Release candidates marked with suffix (e.g. rc)
    - **Stable**: Stable versions.
  - **Number**: Version number. Can be generated automatically according to semver or date based versioning.
  - **Scope**: Delivered features, bug fixes, improvements in the version.

Versions are can be generated automatically when all of the features in the release scope has been implemented or based on time. Also can be created manually.
Version cannot be created before the development phase. Rules for creating the versions:
  - If the release is in development phase -> Prerelease is generated.
  - If the release is in testing phase -> Release candidate is generated.
  - If all feature in **Ready for Release** status -> Stable version is generated.
  - If the release has already had stable version -> Only hotfix version can be created.

## Feature
Feature are related to the product and released in a release version. Feature has the following attributes:
  - **Name**: Name of the feature
  - **Description**: Logner description about the feature.
  - **Use Cases**: Use cases in gherkin format.
  - **Status**: A feature moves through different statuses throughout its lifecycle, reflecting its progress from **idea** to **implementation** and **release**.
    - **Planned**: The feature is defined but **not yet in development**.
    - **In Design**: The **technical aspects, architecture, and use cases** are being refined.
    - **In Development**: Developers are **actively working** on building the feature.
    - **In Testing**: The feature is undergoing **quality assurance (QA) and user acceptance testing (UAT)**.
    - **Ready for Release**: The feature has **passed testing** and is waiting for **deployment or distribution**.
    - **Released**: The feature is **available in production** and accessible to users.
    - **Deprecated**: The feature is still present but **no longer actively maintained** or recommended for use.
    - **Removed**: The feature has been **completely removed** from the product.
  - **Priority**: Defines how critical the feature is (e.g., High, Medium, Low).
  - **Dependencies**: Lists other features or components required for implementation.
  - **Tags**: Helps organize features by domain (e.g., Security, Performance, UI/UX).
  - **Release**
  - **Release Version**
  - **Remove Version**

### Feature Lifecycle
```mermaid
stateDiagram-v2
  direction LR
  
  classDef status color:#333333
  classDef planned fill:#87CEEB
  classDef design fill:#C8A2C8
  classDef development fill:#00BFFF
  classDef testing fill:#FFA500
  classDef ready fill:#FFD700
  classDef released fill:#228B22
  classDef deprecated fill:#FF4500
  classDef removed fill:#808080

  [*] --> Planned
  Planned --> InDesign
  InDesign --> InDevelopment
  InDevelopment --> InTesting
  InTesting --> ReadyForRelease
  ReadyForRelease --> Released
  Released --> Depricated
  Released --> Removed
  Depricated --> Removed
  Removed --> [*]

  class Planned status planned
  class InDesign status design
  class InDevelopment status development
  class InTesting status testing
  class ReadyForRelease status ready
  class Released status released
  class Deprecated status deprecated
  class Removed status removed

  InDesign: In Design
  InDevelopment: In Development
  InTesting: In Testing
  ReadyForRelease: Ready for Release  
```

#### Planned
The feature is defined but not yet defined fully. For moving it to the **In Design** status the feature must have the following attributes defined and approved:
  - Name
  - Description
  - Use Cases
  - Priority
  - Tags
  - Target Release

#### In Design
Focusing on clarify and finalizing requirements and use cases. Identifying dependencies. The feature can be moved to next status if requirements are approved by stakeholders and developers.

#### In Development
Development is in progress.

#### In Testing
Test are running. Can be moved to next status if all scheduled tests has been sucessfully executed by stakeholders or QA Engineers.

#### Ready for Release
The feature is implemented and approved by contributors and stakeholders. Release version must be defined.

#### Released
The feature has been released.

#### Depricated
The feature is marked as depracted and will be removed in the releases. Remove version should be defined.

#### Removed
The feature is removed from the product. It is not available anymore.

## Bug
Bugs has following attributes:
  - **Summary**: Show description about the bug.
  - **Affected Versions**: Version where the bug can be reproduced.
  - **Reproducion Steps**: Steps for reproducing the bug.
  - **Current Behavior**: How the feature currently works.
  - **Expected Behavior**: How the feature should work.
  - **Feature**: Releated feature.
  - **Use Case**: Releated use case of the feature.
  - **Attachments**: Logs, screenshots...
  - **Fix Versions**: Versions that contains the fix for the bug.
  - **Severity**:
    - **Blocker**
    - **Critical**
    - **Major**
    - **Minor**
  - **Status**:
    - **New**: Bug is reported.
    - **Confirmed**: QA and developers validate that the issue exists.
    - **In Progress**: Fixing is ongoing.
    - **Fixed**: Developer resolves the issue but needs verification.
    - **Verified**: QA confirms that the bug is fixed.
    - **Closed**: Bug is officially resolved.
  
```mermaid
---
title: Bug Lifecycle Workflow
---
stateDiagram-v2
  direction LR

  classDef status color:#333333
  classDef new fill:#FF4500
  classDef confirmed fill:#FF6347
  classDef inProgress fill:#FFA500
  classDef fixed fill:#FFD700
  classDef verified fill:#32CD32
  classDef closed fill:#228B22
  classDef reopened fill:#87CEEB

  [*] --> New
  New --> Confirmed
  Confirmed --> InProgress
  InProgress --> Fixed
  Fixed --> Verified
  Verified --> Closed
  Closed --> [*]
  Verified --> InProgress

  class New status new
  class Confirmed status confirmed
  class InProgress status inProgress
  class Fixed status fixed
  class Verified status verified
  class Closed status closed
  class Reopened status reopened
```

# Authorization
Every needs to be authorized for getting the data. Authorization only can work via external sources. The followings are supported:
  - **Microsoft**
  - **Google**
  - **GitHub**
  - **GitLab**