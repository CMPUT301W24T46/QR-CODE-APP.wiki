# Organizer

### OrganizerActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provide a button for creating event | CreateEventActivity |
| Provide a button for joining event | BrowseEventActivity |
| Provide a button for viewing notifications | UserNotificationActivity |
| Navigate to the respective activities on button clicks | |

### Organizer
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Stores name of organizer | Event |
| Stores email of organizer | |
| Stores phone number of organizer | |
| Maintains a collection of events the organizer hosts | |


# Attendee
### AttendeeActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provide a button for joining the event | BrowseEventActivity |
| Provide a button for viewing notifications | UserNotificationActivity |
| Navigate to the respective activities on button clicks | EventinfoActivity |
| Provide a switch to activate or deactivate geolocation|  |

### AttendeeListActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Lists all attendees who has checked in to the event | Organizer |
| Displays name and number of check-ins for each attendee | Attendee |
| Provides a notify attendees button to allows organizer to send notifications to all attendees | UserController |

### Attendee
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Stores name of attendee | Event |
| Stores email of attendee | |
| Stores phone number of attendee | |
| Stores profile image of attendee | |
| Maintains a list of events the attendee participates in | |


# Administrator
### Administrator
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Responsible for the infrastructure that the event runs on | Event |
| Browse and remove images | User |
| Browse and remove profiles | |
| Browse and remove events | |

### AdministratorAcitivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|

# User

### UserNofiticationsActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays notifications with category, message,  date, and associated images | UserDB |
| Allows organizers to view and manage sent notifications | |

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
| Displays a button for viewing list of attendees for event | AttendeeListActivity |
| Displays a button for viewing QRCode| QRCodeInfoActivity |
| Displays a button for updating event details | UpdateEventActivity |
| Displays a button for viewing locations of attendee check-ins | MapActivity |
| Navigate to the respective activities on button clicks | Organizer |

### EventListActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Lists all organized events with name and date| Organizer |
| Allows organizer to view the details of each individual event | EventInfoActivity |
| Redirects organizer to EventInfoActivity once an event is selected | EventController |

### BrowseEventsActivity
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
| Stores name of event | QRCheckInApp |
| Stores date of event | Organizer |
| Stores location of event | Attendee |
| Stores QRCode associated with the event | |
| Associates with the organizer of event | |
| Maintains list of attendees who has checked-in | |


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
| Provides a button for sharing QR Code | QRCode |
| Allows organizer the option to copy QRCode info | QRController |
| Allows sharing on social media platforms | |


### QRCheckInAppActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|

### QRController
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Interacts with the Zebra crossing or Google QRcode scanning libraries | QRCodeDB |
| Generate QR codes for new events | |
| Validate attendee check-ins | |

### QRCode
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Stores a unique passkey of the code | Attendee |
| Stores an image of the QRCode | Organizer |
| Keeps track of the events associated with the QRCode | |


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

### MapActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Display a map with geolocations of attendee check-ins | UserController |
| Places a visual marker for each attendee | EventController |
| Provides buttons for zoom in and out of the map | Organizer |
| Updates markers in real-time as new check-ins occur | |

### Map
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Converts geolocation data into markers on the map| Attendee |
| Verify presence of attendees using geolocation | Event |
| Integrate with external mapping and geolocation APIs or services | QRCheckInApp |
| | Organizer |



### MapController