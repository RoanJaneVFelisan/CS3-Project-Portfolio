# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate
  
---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| Student | It represents the student body, the primary group that will use the system. | They are the main users who will interact with the process. |
| ManagementCommittee | Represents the committee responsible for evaluating, reviewing, and approving submitted over-the-curfew requests, including the reviewer's name, position, and department. | It is needed to manage the review and decision-making process—allowing authorized members to verify the details of a submitted OTC form and officially update its status to approved or rejected. |
| OTCForm | Represents an official request submitted by a student, containing the reason for staying late, date, etc. | It is needed to record request details between the student, supervising teachers, and the Management Committee. |
| Teacher | Represents a teacher distinct from the Management Committee who oversees activities or receives OTC request status updates. | It is needed so supervising or involved teachers are modeled separately from approvers and can view status and receive notifications. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Student - OTCForm (1 to 0..*) | One student can file zero or more OTC Forms, but each OTC Form must belong to exactly one student. |
| ManagementCommittee - OTCForm (1 to 0..*) | The Management Committee can review, approve, or reject zero or more OTC Forms. Each OTC Form is handled by it.  |
| Teacher - OTCForm (0..* to 0..*) | A teacher can oversee zero or more OTC Forms, and an OTC Form can have zero or more teachers assigned to oversee it. This is a many-to-many relationship. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

OTCForm sits at the center of the system and holds all the details of a request to stay past curfew.
Filing: A Student submits an OTCForm with details like the activity, schedule, venue, facilities, and participating students.
Supervision: Assigned Teachers are linked to the OTCForm to oversee the activity and track its progress.
Review & Approval: The ManagementCommittee evaluates the OTCForm and updates its status to approved or rejected.
Notifications: The OTCForm sends email updates, allowing both the Student and Teacher to receive notifications and view the current status. 
