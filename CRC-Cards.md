# Organizer
### Organizer
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Maintains a collection of events | Event |
| Creates and organizes events | Attendee |
| Generate, reuse, and share QR codes| QRCode |
| Send notifications to attendees | |
| View list of attendees| |
| View frequency and locations of attendee check-ins | |
| Monitor real-time data on attendance |  |


# Attendee






# Administrator





# Event

### Event
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Stores name, data, location, and organizer of event | |
| Holds a QR code associated with the event | QRCode |
| Maintains list of attendees who has checked-in | | 


### EventDB
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Supplies real-time data on attendance | |
| Create new event | |
| Update events | Event |
| Delete events | |


### EventDBConnector
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Connects to FireStore Database | EventDB |


# QRCode