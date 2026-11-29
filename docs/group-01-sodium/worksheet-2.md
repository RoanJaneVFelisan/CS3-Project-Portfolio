# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 | Student | Files and requests the OTC form |
| 2 | Management_Committee | Reviews and approves the submitted OTC form by the student |
| 3 | OTC_Form | File containing the request by the student representative to the MANCOM |
| 4 | Email | System message sent to the involved students and teachers regarding the approval status of the OTC form |
| 5 | Teacher | Receives the email regarding the OTC form's approval status |

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 | Student | Files / Requests | OTC_Form |
| 2 | Management_Committee | Reviews / Approves | OTC_Form |
| 3 | OTC_Form | Emailed to | Student / Teachers |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 |Student |The primary users of this system |
| 2 |ManagementCommittee |The ones receiving the requests submitted by the students |
| 3 |OTCForm |The object being interacted with by the students and MANCOM |
| 4 |Teacher |The supervising or notified teacher distinct from the Management Committee |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Student

**Purpose:**  
Represents the student requesting an OTC approval

#### Attributes

| Attribute | Description |
|:---:|---|
|student_id_number: str|identifier for each student|
|name: str|Full name of the student|
|sex: str |Biological sex|
|age: int |Age of the student|
|grade_section: str |Grade and section assigned to the student|

#### Methods

| Method Name | What does it do? |
|---|---|
|file_OTC() |It allows a student to file an OTC Form
|receive_notification() |Receives updates or approval notices regarding an OTC form |
|view_status() |Allows student to check the current approval status of their form |

---

### Class No. 2

**Class Name:** ManagementCommittee

**Purpose:**  
Represents the committee responsible for evaluating and approving submitted requests

#### Attributes

| Attribute | Description |
|---|---|
|position: str |Member’s role/title within the MANCOM |
|name_of_the_approver: str |Full name of the reviewer |
|department: str |Department/office the member belongs to |

#### Methods

| Method Name | What does it do? |
|---|---|
|reviews_OTC_form() |Reads and verifies the details of the submitted OTC form|
|approves_OTC_form() |Updates form status to approved |
|rejects_OTC_form() |Updates form status to rejected |

---

### Class No. 3

**Class Name:** OTCForm

**Purpose:**  
Represents the over-the-curfew request record itself

#### Attributes

| Attribute | Description |
|---|---|
|form_id: str |Unique identifier for each OTC Form |
|status: str |Current approval status of the form |
|activity: str |Specific event/activity requested |
|schedule: list |Date and time when the activity will take place| 
|teacher_overseeing: str |Full name of the teacher |
|venue: str |Locations where the activity will take place |
|facilities_to_be_used: list|List of equipment, rooms, facilities, or materials needed for the activity |
|list_of_students: list| Full name, grade and section of the students |

#### Methods

| Method Name | What does it do? |
|---|---|
|send_email() |The approved OTC forms are emailed to the students and teachers |

---

### Class No. 4

**Class Name:** Teacher

**Purpose:**  
Represents a teacher involved in supervising activities or receiving OTC request status updates

#### Attributes

| Attribute | Description |
|---|---|
|teacher_id: str |Unique identifier for each teacher |
|name: str |Full name of the teacher |
|department: str |Department or subject area the teacher belongs to |

#### Methods

| Method Name | What does it do? |
|---|---|
|receive_notification() |Receives updates or approval notices regarding an OTC form |
|view_status() |Allows teacher to check the current approval status of their form |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 |Student |Association |OTCForm |A student files/submits the OTC form |
| 2 |ManagementCommittee |Association |OTCForm |The MANCOM reviews and approves/rejects the OTC form |
| 3 |OTCForm |Association |Teacher |The approved OTC form is emailed to the teacher |
| 4 |OTCForm |Association |Student |The approved OTC form is emailed to the students |
| 5 |OTCForm |Composition |Student |An OTC form belongs to a student. It can’t exist without a student request |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
