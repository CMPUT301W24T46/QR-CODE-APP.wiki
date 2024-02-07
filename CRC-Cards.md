# Organizer
### Organizer
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Maintains a collection of events | Event |
| Creates and organizes events | Attendee |
| Generate, reuse, and share QR codes| QRCode |
| Send notifications to attendees | Administrator |
| View list of attendees| |
| View frequency and locations of attendee check-ins | |
| Monitor real-time data on attendance |  |

### UserDB
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Manages storage and retrieval of user data |  |
| Assigns and manages user roles | |


### UserDBConnector

# Attendee

###Attendee
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
|Use the provided QRcode to check into the event | Organizers |
|Customize individual profile information | QRcode |
| Receive event updates from the organizers | Event |
| View event details and announcements within the app |  |




# Administrator





# Event

### Event
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Stores name, data, location, and organizer of event | QRCode |
| Holds a QR code associated with the event | |
| Maintains list of attendees who has checked-in | | 


### EventDB
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Read events from database | Event |
| Create new event  | |
| Update events | |
| Delete events | |


### EventDBConnector
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Connects to FireStore Database | EventDB |


# QRCode