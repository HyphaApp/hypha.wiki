# Standard Operating Procedures
The following Standard Operating Procedures (SOPs) guide all decision-making, development, and operations regarding Hypha. The goal of these SOPs is to ensure consistent, efficient, transparent, and collaborative decision-making to support and benefit the entire Hypha community.
Initial Review

We welcome all contributions to Hypha. All contributions are reviewed by the Hypha Lead Developer and OTF Product Manager and are divided into the following categories: maintenance, minor, and major. The decision-making, implementation, and notification process for each category is outlined below. 

# Maintenance Updates

A Maintenance Request is defined as issue management, refactoring code, etc.

The Lead Developer can unilaterally make decisions about and implement all maintenance requests. They will document all Maintenance Requests in the Hypha Release Notes.
Minor Changes

### Minor Changes are defined as changes or modifications that do not have a significant impact on the functionality, maintainability, security, or cross-project implications. These include but are not limited to security improvements and bug fixes. 

All Minor Changes are reviewed by the Hypha Lead Developer and OTF Product Manager, who must agree on how to proceed. If the Hypha Lead Developer and OTF Product Manager are not able to reach an agreement, the decision is referred to the Maintainers Group. 

Once a decision regarding a Minor Change has been made, the relevant Implementers execute the change. 

The Hypha Lead Developer documents all Minor Changes in the [Hypha Release Notes](https://github.com/HyphaApp/hypha/releases). In addition, the Hypha Lead Developer reviews the Release Notes with the Maintainers on a regular basis. 
Major Changes

### Major changes are defined as changes or modifications that have a significant impact on the functionality, maintainability, security, or cross-project implications These include but are not limited to feature development. 

All Major Changes are reviewed by the Maintainers, who must agree - either through consensus or through a vote - on how to proceed. The Maintainers should consult with Implementers as necessary and appropriate on all Major Changes; however, Implementers do not vote on Major Changes.  If the Maintainers are not able to reach an agreement, the decision is referred to the Owner for final decision.

In order to facilitate the development and adoption of major changes, we recommend that all major changes go through a two step review process. The first step in this process - Scoping Review - is highly recommended and the second step - Pull Request Review - is required. 

## Scoping Review (Highly Recommended)

In order to increase transparency, enable feedback, and facilitate the ultimate adoption of proposed major changes, we recommend that the general scope of all major changes are reviewed by the Maintainers prior to development. 

All Contributors who would like to implement a Major Change can receive feedback on their recommendation from the Maintainers by submitting a [Scoping Review Form](https://github.com/HyphaApp/hypha/issues/new?assignees=&labels=Type%3A+Scoping%2Cscoping&template=scoping_review_form.md&title=). This form requests information about the overall goal, basic scope, and features of the proposed change. The Maintainers, in consultation with Implementers as necessary, review and provide feedback on all submissions to facilitate the ultimate adoption of the change and ensure the proposed change will benefit the Hypha community.

This review process is highly recommended in order to facilitate the adoption of proposed changes, but is not required. Further, this process is not a substitute for a full technical and design review. All Major Changes must go through a thorough technical review prior to being adopted into Hypha. 

## Pull Request Review (Required)

In order to ensure the security, integrity, and functionality of Hypha, all Pull Requests must be reviewed and approved by the Maintainers prior to adoption into Hypha. In order to inform the Maintainers decision, the Lead Developer/Implementers will conduct a thorough technical and design review of all Pull Requests and provide feedback and their recommendations to the Maintainers regarding the Pull Request. If the Maintainers are not able to reach an agreement, the decision is referred to the Owner for final decision.

All technical Pull Requests should be submitted through Github. In addition, Contributors submitting a Pull Request should also submit the following Pull Request Form, which requests information about the overall goal and features of the proposed change, as well as confirmation of the different types of tests that have been performed. 

The Lead Developer with support from the OTF Product Manager documents all changes in the Hypha Release Notes, including a short summary with screenshots and relevant links for further details.