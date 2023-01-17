## **Introduction**

The project is the enhanced version of a submission. A project can be created only after the `Accepted` state(approved by staff) of a submission. It is a process to review the legalities of an application(PAF), get applicant details(like bank details and etc), and avail the funds to an applicant via contracts and invoices. We will learn more about its terminology, workflow, usage, and implementation below. First, Let's start with its terminology.

## **Terminology**

There are a few terms that are a bit strict to its business logic like Project Approval Form(PAF), Contracts, and Invoices.

### **KeyTerms**
1. **Project**: A project is just like another form of submission but one level above to the submission, that holds its most of the information and acts like a basic and most important entity for the funding. 
2. **Project Approval Form(PAF)**: PAF is an extended version of the Project. It is a stream form generated via wagtail dashboard and attach to the respective fund. It is generally responsible for legal questions' answers by staff. It has to be approved by PAFReviewerRoles(needs to add in Project Settings, wagtail dashboard) and then require final approval by contracting+aapproval role. PAFReviewerRoles are generally compliance attorneys, staff members, or finance members.
3. **Contract**: It is an updated version of the downloaded approved PAF with some changes/updates by contracting(role) members that have to be downloaded and signed by the contractor/project user(owner) and upload back to the system. Then it can be approved by staff members.
4. **Invoice**: Invoice is self-explanatory, it will help applicants to get the fund against their applications. Invoices also has to go through multiple approvals like staff approval, and finance approval.


## Workflow

**Project statuses**: Commited -> Waiting for approval -> Contracting -> In Progress -> Closing -> Complete

1. **Commited**: It is the first stage of a project. When a submission gets approved or converted into a project, the project automatically gets into its first state called `Commited`. Now, 'Vendor Form' and 'Project Approval Form' needs to be checked or filled by the staff members and there are optional 'Supporting Documents' section as well where staff members can upload the required or optional documents. Now a lead or any other staff member can send a project for approval(Send For Approval) and project status will get changed to `Waiting For Approval`. 
2. **Waiting for Approval**:
3. **Contracting**:
4. **In Progress**:
5. **Closing**:
6. **Complete**:

### **Related User or Users' Group**
1. Contractor/Applicant
2. Staff (PM, VP)
3. Finance
4. Contracting (compliance attorneys)
5. Contracting + Approver (PAF's final approver)