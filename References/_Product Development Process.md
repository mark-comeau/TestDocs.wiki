# Product Development Process

```mermaid
flowchart LR
subgraph SpecificationDocuments[Specification Documents]
    subgraph ProductSpecification[Product Specification]
        ProductContents[[Contents]]
        ProductOverview[1. Overview]
        ProductArchitecture[2. Architecture<br/>Features]
        ProductModules[3. Modules]
        ProductNotes[4. Notes/Additional<br/>Information]
        ProductReferences[5. References]
    end
    subgraph ArchitectureSpecifications[Architecture Feature Specification]
        ArchitectureContents[[Contents]]
        ArchitectureOverview[1. Overview]
        ArchitectureStories[2. Stories]
        ArchitectureNotes[3. Notes/Additional<br/>Information]
        ArchitectureReferences[4. References]
    end
    subgraph ModuleSpecifications[Module Specification]
        ModuleContents[[Contents]]
        ModuleOverview[1. Overview]
        ModuleFeatures[2. Features]
        ModuleNotes[3. Notes/Additional<br/>Information]
        ModuleReferences[4. References]
    end
    subgraph FeatureSpecifications[Feature Specification]
        FeatureContents[[Contents]]
        FeatureOverview[1. Overview]
        subgraph FeatureStories[2. Stories]
            UserStories[2.1. User<br/>Stories]
            DeveloperStories[2.2. Developer<br/>Stories]
        end
        FeatureMockups[3. Mockups/<br/>Wireframes]
        FeatureNotes[4. Notes/Additional<br/>Information]
        FeatureReferences[5. References]
    end
    ProductArchitecture ---> ArchitectureSpecifications
    ProductModules --> ModuleSpecifications
    ModuleFeatures --> FeatureSpecifications
end
subgraph GitHubIssues[GitHub Issues]
    subgraph StoryIssues[Story Issues]
        ArchitectureStory1{{Issue 1 - Architecture Feature Story}}
        ArchitectureStory2{{Issue 2 - Architecture Feature Story}}
        FeatureStory1{{Issue 3 - Feature Story}}
        FeatureStory2{{Issue 4 - Feature Story}}
        FeatureStory3{{Issue 5 - Feature Story}}
        FeatureStory4{{Issue 6 - Feature Story}}
        ArchitectureStories --> ArchitectureStory1
        ArchitectureStories --> ArchitectureStory2
        UserStories --> FeatureStory1
        UserStories --> FeatureStory2
        DeveloperStories --> FeatureStory3
        DeveloperStories --> FeatureStory4
    end
    subgraph TaskIssues[Task Issues]
        TaskIssue1{{Issue 7 - Task}}
        TaskIssue2{{Issue 8 - Task}}
        TaskIssue3{{Issue 9 - Task}}
        TaskIssue4{{Issue 10 - Task}}
        TaskIssue5{{Issue 11 - Task}}
        TaskIssue6{{Issue 12 - Task}}
        TaskIssue7{{Issue 13 - Task}}
        TaskIssue8{{Issue 14 - Task}}
        TaskIssue9{{Issue 15 - Task}}
        ArchitectureStory1 --> TaskIssue1
        ArchitectureStory1 --> TaskIssue2
        ArchitectureStory2 --> TaskIssue3
        FeatureStory1 --> TaskIssue4
        FeatureStory2 --> TaskIssue5
        FeatureStory2 --> TaskIssue6
        FeatureStory3 --> TaskIssue7
        FeatureStory4 --> TaskIssue8
        FeatureStory4 --> TaskIssue9
    end
end
```

## Specification Documents
The following documents are used to specify a Product.

- Product Specification
  - Architecture Feature Specifications
  - Module Specifications
    - Feature Specifications

### Product Specification
A Product Specification document describes the Product with the following sections.

- Contents
- 1\. Overview
- 2\. Architecture Features
  - _List of Architecture Features with a link to each associated Architecture Feature Specification document._
- 3\. Modules
  - _List of Modules with a link to each associated Module Specification document._
- 4\. Notes/Additional Information
- 5\. References

### Architecture Feature Specification
An Architecture Feature Specification document describes each Architecture Feature with the following sections.

- Contents
- 1\. Overview
- 2\. Stories
  - _List of Stories with links to Architecture Feature Story Issues._
  - _Can reference a subfeature that has its own Architecture Feature Specification document._
  - _Includes Test Cases._
- 3\. Notes/Additional Information
- 4\. References

### Module Specification
A Module Specification document describes each Module with the following sections.

- Contents
- 1\. Overview
- 2\. Features
  - _List of Features with a link to each associated Feature Specification document._
- 3\. Notes/Additional Information
- 4\. References

### Feature Specification
A Feature Specification document describes each Module Feature with the following sections.

- Contents
- 1\. Overview
- 2\. Stories
  - 2\.1. User Stories
    - _List of User Stories with links to Feature Story Issues._
    - _Can reference a subfeature that has its own Feature Specification document._
    - _Includes Test Cases._
  - 2\.2. Developer Stories
    - _List of Developer Stories with links to Feature Story Issues._
    - _Can reference a subfeature that has its own Feature Specification document._
    - _Includes Test Cases._
- 3\. Mockups/Wireframes
- 4\. Notes/Additional Information
- 5\. References

---

## GitHub Issues

### Story Issues
Story Issues are created from Architecture Feature Stories, Feature User Stories, and Feature Developer Stories.

- Product Specification
  - Architecture Feature Specifications
    - ***Architecture Feature Story Issues***
  - Module Specifications
    - Feature Specifications
      - ***User Story Issues***
      - ***Developer Story Issues***

#### Architecture Feature Story Issue
Architecture Feature Story Issues are created for Architecture Features Stories with the following sections.

- Contents
- 1\. Overview
- 2\. Approvals/Dependencies
  - [ ] Solution Architecture Approval
- 3\. Functionality
- 4\. Test Cases
- 5\. Acceptance Criteria
- 6\. Notes/Additional Information
- 7\. References

**Notes:**
- Each Issue will be assigned a Label: `arch-{Architecture}`
  - e.g. `arch-SignalR`, `arch-ArangoDB`
- Where appropriate, each Issue will be assigned a Branch: `{IssueNumber}-{IssueTitle}`
  - e.g. `1234-add-messagepack`
  - Associated Task Issues will merge into this branch through a Pull Request.
  - The `main` branch will be updated from this branch through a Pull Request.

#### Feature Story Issue
Feature Story Issues are created for Feature User Stories and Feature Developer Stories with the following sections.

- Contents
- 1\. Overview
- 2\. Approvals/Dependencies
  - [ ] Product Design Approval
  - [ ] Solution Architecture Approval
- 3\. Functionality
- 4\. Test Cases
- 5\. Acceptance Criteria
- 6\. Notes/Additional Information
- 7\. References

**Notes:**
- Each Issue will be assigned a Label: `feat-{Feature}`
  - e.g. `feat-Customer`, `feat-SalesOrder`
- Where appropriate, each Issue will be assigned a Branch: `{IssueNumber}-{IssueTitle}`
  - e.g. `1235-customer_new`, `1236-sales-order_save`
  - Associated Task Issues will merge into this branch through a Pull Request.
  - The `main` branch will be updated from this branch through a Pull Request.

### Task Issue
Task Issues are created from Story Issues.

- Product Specification
  - Architecture Feature Specifications
    - Architecture Feature Story Issues
      - ***Task Issues***
  - Module Specifications
    - Feature Specifications
      - User Story Issues
        - ***Task Issues***
      - Developer Story Issues
        - ***Task Issues***
 
**Notes:**
- Each Issue will branch from the associated Story Issue's branch and merge back using a Pull Request.
