**Note**: This page needs to stay in **sync** with the [Database Schema Reference Page](https://github.com/TTUSDC/CPCEEDWebAppBackend/wiki/Database-Schema-Reference)


# Contents
1. [Activity & Event points](#activity--event-points)
2. [Users](#users)
3. [Events](#events)
4. [Reports](#reports)

# Activity & Event points
# Users
# Events

Events would be stored in the `events` object.
When a student user loads the "Events" page, the `events` object would be queried for both events created by coordinators and events created by their mentor.
When a coordinator user loads the page, all events would be displayed.

- UID
    - A unique identifier for the event in our database
    - Will let us identify the event from among the many in the database
- Creator
    - The user that created the event
    - Important for determining who can see the event. The coordinator would also serve as the contact for the event
- Category
    - The "type" of the event. One of eight categories defined by the CPCEED program
    - Allow the correct category in the student's points to be incremented
- Date/Time
    - When the event will be held
    - Let users know when they should attend the event
- Location
    - Where the event will be held
    - Allow users to navigate to the event
- Title
    - A string that gives some descriptive designation for the event
    - Give users a way of referring to the event. This could be important for signage guiding students to events
- Description
    - An explanation of what the event is about
    - Give students more information to use when deciding whether they want to attend an event
- Images
    - Images related to the event
    - Give students more information to use when deciding whether they want to attend an event


# Reports
Reports would be stored in the `reports` object.
When a student user loads the "Activity" page, the `reports` object would be queried for reports that are associated with their UID.
When a coordinator user loads the "Pending Reports" page, the `reports` object would be queried for unapproved reports.

## All Types of Reports

- UID
    - A unique identifier for the report in our database
    - Will let us identify the report from among the many in the database
- Type
    - Specifies whether the report is for an event or for another point worthy occasion
    - Depending on the type of the report, the database should store different information within the `report` object
- Approval Status
    - Whether or not the report has been approved by a coordinator
    - Allows coordinators to control who gets points
- Student
    - The UID of the student associated with the report
    - Allow the correct student's points to be incremented
- Verification
    - "Proof" that they attended an event or point worthy occasion. Possibilities include:
        - A professor's contact info if they had a meeting with a professor
        - A verification code from an event
    - Coordinators need to have some grounds for accepting/rejecting a report

## Event Reports

- Event UID
    - The unique identifier for the associated event
    - Allows the report to be directly linked to its source

When the coordinator loads up the "Pending Reports" page, they would only see one item per event.
All of the reports associated with that event would be visible as sub-items.
The date would be retrieved from the event, for sorting purposes.
When the coordinator approves the combined report, client-side code updates the indicated point values for all students that submitted reports, and toggles all associated reports to "approved" status.

When a student loads up the "Activity" page, the date of the report would be retrieved from the event, for sorting purposes.

## Other Reports

- Category
    - The kind of occasion this report is linked to
    - Important for incrementing the correct category in a student's points
- Date/Time
    - When the report was created
    - Allow coordinators to sort occasion reports by oldest
- Location
    - Where the associated occasion took place
    - Allow coordinators to identify the associated occasion
- Title
    - A string that gives some descriptive designation for the associated occasion
    - Give users a way of referring to the occasion
- Description
    - An explanation of what the occasion was about
    - Give coordinators more information to use when deciding whether they want to approve the report

When the coordinator loads up the "Pending Reports" page, the date of the report would be used for sorting purposes.
When the coordinator approves the report, client-side code updates the indicated point values for the associated student and toggles report status to "approved."

When a student loads up the "Activity" page, the date of the report would be used for sorting purposes.
