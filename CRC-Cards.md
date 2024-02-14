# Organizer

### OrganizerActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays a button for creating event. Redirects to CreateEventActivity | Organizer |
| Displays a button for joining event. Redirects to BrowseEventActivity | CreateEventActivity |
| Displays a button for viewing notifications. Redirects to UserNotificationActivity | BrowseEventActivity |
| | UserNotificationActivity |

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



# Attendee
### AttendeeListActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays the list of attendees who has checked in to the event | Organizer |
| Displays name and number of check-ins for each attendee | Attendee |
| Displays a notify attendees button that opens a fragment for editing the notification | UserController |
| Allows organizer to edit notification message | |
| Sends notification to attendees once confirm button is clicked | |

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

### UserNofiticationsActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays a list of notifications  | UserDB |
| Shows category, message,  date, and the associated images for each notification | UserController |
| Allows organizers to view sent notifications | |
| Allows all users to view notifications received | |

### UserDB
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Manages storage and retrieval of user data | Organizer |
| Assigns and manages user roles (Organizer, Attendee, Admin) | Attendee |
| Allow Administrator to assign and manage user roles | Administrator |
| Allow Organizers to view the database | UserDBConnector |
| Manages profile picture uploads and deterministically generated profile images | |
| Manages notification messages for each user | |



### UserDBConnector
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Connects to FireStore Database | UserDB |




# Event
### EventInfoActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays a button for viewing a list of attendees for event. Redirects to AttendeeListActivity | Event |
| Displays a button for viewing QRCode. Redirects to QRCodeInfoActivity| QRCode | EventController |
| Displays a button for updating event details. Redirects to UpdateEventActivity | AttendeeListActivity |
| Displays a button for viewing locations of attendee check-ins. Redirects to EventLocationActivity | QRCodeInfoActivity |
| | UpdateEventActivity |
| | EventLocationActivity |

### EventListActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays a list of all existing events with name and date| Event |
| Allows organizer to view the details of each individual event | EventActivity |
| Redirects organizer to EventActivity once an event is selected | EventController |


### BrowseEventActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays a list of all available public events in the database. Accessible to all users| Event |
| Allows users to view the details of each event | EventActivity |
| | EventController |

### CreateEventActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Takes input from organizer to create event with name, date, and description | Event |
| Gives organizer the option to add an image for an existing QR Code | Organizer |
| Send event information to EventController on click on confirm button | EventController |
| Redirects organizer to EventInfoActivity to view details of event | EventInfoActivity |

### UpdateEventActivity 
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Allows organizer to edit the name, date, and description of event | Organizer |
| Allows organizer to upload image for the event poster | Event |
| Redirects organizer to EventInfoActivity on click of confirm button | EventController |


### Event
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Stores name, data, location, and organizer of event | QRCheckInApp |
| Holds a QR code associated with the event | Organizers |
| Maintains list of attendees who has checked-in | Administrator |
|  | Attendee |


### EventDB
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Read events from database | Event |
| Create new event  | EventDBConnector |
| Update events | |
| Delete events | |


### EventDBConnector
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Connects to FireStore Database | EventDB |


# QRCheckInApp

### EventQRActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays the an image of the QR Code for the selected event | Organizer |
| Displays a button for sharing QR Code | QRCode |
| Gives organizer the option to copy QRCode info or share to popular social media apps | QRController |


### QRCheckInAppActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|

### QRcode
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| The image passkey that the attendee holds to enter the event | Attendee |
| Interacts with the Zebra crossing or Google QRcode scanning libraries | Organizer |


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