# USE CASE DIAGRAM
## APU Snooker Club Website

### Description

This Use Case Diagram illustrates the interactions
between website visitors and the APU Snooker Club
website. It identifies the main functions available
to visitors, including browsing club information,
viewing classes, making booking demonstrations,
registering for membership and providing feedback.

```mermaid
usecase-beta
direction LR

actor Visitor("Website Visitor")

systemBoundary "APU Snooker Club Website"

    Home("View Homepage")
    About("View About Us")
    Rules("View Snooker Rules")
    Equipment("View Equipment")
    Gallery("View Gallery")
    FAQ("View FAQs")

    Classes("View Classes")
    Levels("View Learning Levels")
    Timetable("View Timetable")
    Booking("Submit Booking Form")

    Events("View Events")
    Announcements("View Announcements")

    Membership("View Membership")
    Registration("Submit Registration Form")

    Contact("View Contact Information")
    Enquiry("Submit Enquiry")
    Feedback("Submit Feedback")

    Search("Search Website")

end

Visitor --> Home
Visitor --> About
Visitor --> Rules
Visitor --> Equipment
Visitor --> Gallery
Visitor --> FAQ

Visitor --> Classes
Visitor --> Levels
Visitor --> Timetable
Visitor --> Booking

Visitor --> Events
Visitor --> Announcements

Visitor --> Membership
Visitor --> Registration

Visitor --> Contact
Visitor --> Enquiry
Visitor --> Feedback

Visitor --> Search
```
