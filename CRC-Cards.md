# Organizer
### Organizer
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Maintains a collection of events | Event |
| Creates and organizes events | Attendee |
| Generate, reuse, and share QR codes| QRCheckInApp |
| Send notifications to attendees | Administrator |
| View list of attendees| |
| View frequency and locations of attendee check-ins | |
| Monitor real-time data on attendance |  |

### OrganizerActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|


# Attendee

### Attendee
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Use the provided QRcode to check into the event | Organizers |
| Customize individual profile information | QRCheckInApp |
| Receive event updates from the organizers | Event |
| View event details and announcements within the app |  |

### AttendeeActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|

# Administrator

### Administrator
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Responsible for the infrastructure that the event runs on | Organizers |
| Browse/Remove images, profiles, events | Event |

### AdministratorAcitivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|

# User

### UserDB
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Manages storage and retrieval of user data | Organizer |
| Assigns and manages user roles (Organizer, Attendee, Admin) | Attendee |
| Allow Administrator to assign and manage user roles | Administrator |
| Allow Organizers to view the database | UserDBConnector |
| Manages profile picture uploads and deterministically generated profile images | |



### UserDBConnector
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Connects to FireStore Database | UserDB |





# Event

### Event
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Stores name, data, location, and organizer of event | QRCheckInApp |
| Holds a QR code associated with the event | Organizers |
| Maintains list of attendees who has checked-in | Administrator |
|  | Attendee |

### EventActivity 
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|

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


# QRCheckInApp

### QRcode
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| The image passkey that the attendee holds to enter the event | Attendee |
| Interacts with the Zebra crossing or Google QRcode scanning libraries | Organizer |

### QRCheckInAppActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|

### QRCodeDB
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Keeps track of used and unused QRCode | Organizer |
| Create/Modify/Delete QRCodes |  |


### QRCodeDBConnector
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Connects to FireStore Database | QRCodeDB |



# Map

### Map
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Display a map showing attendee check-in locations | Organizer |
| Converts geolocation data into markers on the map| Attendee |
| Verify presence of attendees using geolocation | Event |
| Integrate with external mapping and geolocation APIs or services | QRCheckInApp |

### MapActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|