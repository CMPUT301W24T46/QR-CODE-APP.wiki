# Organizer

### OrganizerActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provide a button for creating event | CreateEventActivity |
| Provides a button for browsing organized events | OrganizedEventsActivity |
| Provide a button for joining event | BrowseEventsActivity |
| Provide a button for viewing notifications | UserNotificationActivity |
| Navigate to the respective activities on button clicks | |

### CreateEventFragment
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Have pop up window| |
| Takes input from organizer to create event with name, date, and description | Event |
| Gives organizer the option to add an image for an existing QR Code | Organizer |
| Send event information to EventController on click on confirm button | EventController |
| Redirects organizer to EventInfoActivity to view details of event | EventInfoActivity |

### OrganizedEventsActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Lists all organized events with name and date| Organizer |
| Allows organizer to view the details of each individual event | EventInfoActivity |
| Provides a search bar to filter through events | EventController |
| Redirects organizer to EventInfoActivity once an event is selected | CreateEventFragment |

### EventInfoFragment
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays a button for viewing list of attendees for event | BrowseAttendeesActivity |
| Displays a button for viewing QRCode| EventQRActivity |
| Displays a button for updating event details | UpdateEventActivity |
| Displays a button for viewing locations of attendee check-ins | MapActivity |
| Navigate to the respective activities on button clicks | Organizer |

### BrowseAttendeesActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Lists all attendees who has checked in to the event | Organizer |
| Displays name and number of check-ins for each attendee | Attendee |
| Provides a notify attendees button to allows organizer to send notifications to all attendees | UserController |

### EventQRFragment
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays the an image of the QR Code for the selected event | Organizer |
| Provides a button for sharing QR Code | QRCode |
| Allows organizer the option to copy QRCode info | QRController |
| Allows sharing on social media platforms | |

### UpdateEventFragment
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Allows organizer to edit the name, date, and description of event | Organizer |
| Allows organizer to upload image for the event poster | Event |
| Redirects organizer to EventInfoActivity on click of confirm button | EventController |

### EventMapActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Display a map with geolocations of attendee check-ins | UserController |
| Places a visual marker for each attendee | MapController |
| Provides buttons for zoom in and out of the map | Organizer |
| Updates markers in real-time as new check-ins occur | Map |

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
| Provides a button for scanning QRCode | QRCheckInActivity |
| Navigate to the respective activities on button clicks | |
| Provide a switch to activate or deactivate geolocation|  |

### QRCheckInActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provides a scanner for user to scan the QRCode | QRController |
| Redirects user to EventActivity on successful scans | QRCode |
| Displays an error message on failed scans | |

### AttendeeAccountFragment
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provides a button for customizing profile | CustomizeProfileActivity |
| Provides a button for configuring privacy settings | ConfigureSettingActivity | 
| Navigate to the respective activities on button clicks | |
| Allows administrators to edit and delete profile | |

### CustomizeProfileActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provides an input field for editing name | UserController |
| Provides an input field for editing phone number | Attendee |
| Provides an input field for editing description | |
| Provides a button for uploading profile image  | |
| Provides a button for deleting profile image | |
| Provides a button for saving changes | |

### ConfigureSettingActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provides a toggle to enable or disable notifications | UserController |
| Provides a toggle to enable or disable geolocation | Attendee |
| Provides a toggle to enable or disable for publicly display user details | |
| Provides a button to delete account | |

### Attendee
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Stores name of attendee | Event |
| Stores email of attendee | |
| Stores phone number of attendee | |
| Stores profile image of attendee | |
| Maintains a list of events the attendee participates in | |


# Administrator

### AdministratorAcitivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provide a button for browsing profiles | BrowseProfileActivity |
| Provide a button for browsing events | BrowseEventActivity |
| Provide a button for browsing images | BrowseImageActivity |

### BrowseProfileActivity  
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Lists profiles of organizers and attendees | UserController |
| Displays name and profile image of each user | CustomizeProfileActivity |
| Provides a button for viewing/modifying user profile | |

### BrowseImageActivity  
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Lists images uploaded by users | UserController |
| Provides a button for viewing/modifying image | DeleteImageActivity |


### BrowseEventActivity  
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Lists events created by organizers | UserController |
| Provides a button for viewing/modifying evebt | ModifyEventActivity |


### DeleteImageActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays the selected image along with the user who uploaded it | UserController |
| Provides a button for deleting the image | |

### DeleteProfileActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays the selected user details | UserController |
| Provides a button for deleting the user | |

### DeleteEventActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays the selected event details | UserController |
| Provides a button for deleting the event | |

### Administrator
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Responsible for the infrastructure that the event runs on | Event |
| Browse and remove images | User |
| Browse and remove profiles | |
| Browse and remove events | |


# User

### UserStartPageActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provides a button to select role as Organizer | UserLoginActivity |
| Provides a button to select role as Attendee | Organizer |
| Provides a button to select role as Administrator | Administrator |
|  | Attendee |
|  | UserSignUpActivity |
|  | QRCheckInActivity |

### UserLoginActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provides an input field for username | UserController |
| Provides an input field for password | Organizer |
| Provides a login button that validates user credentials| Administrator |
| Provides a link that redirects to UserSignUpActivity | |
| Displays error message on invalid login attempts | |

### UserSignUpActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provides an input field for full name of user | UserController |
| Provides an input field for username | Organizer |
| Provides an input field for password | Administrator |
| Provides a button that validates new credentials | |
| Displays error message on invalid username or password | |

### UserNofiticationsActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays notifications with category, message,  date, and associated images | UserDB |
| Allows organizers to view and manage sent notifications | Organizer |
| | Attendee |

### UserController
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Authenticates user login credentials | UserDB |
| Authenticates user sign up credentials | |
| Authorize certain actions based on user role | |
| Automatically assign role to a user on account creations | |
| Notify UserDB to create a new user | |
| Notify UserDB to update details of a user | |
| Notify UserDB to update preferences of a user | |
| Notify UserDB to update events the user hosts or participates in | |
| Notify UserDB to delete a user | | 
| Get name and profile image of a user | |
| Get notifications sent to and received by user for display | |
| Get events the user participates in | |
| Get events an organizer hosts | |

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

### UserAccountActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Provide a button for customizing profile | CreateEventActivity |
| Provide a button for customizing settings | BrowseEventActivity |
| Provide a button for viewing events | UserNotificationActivity |
| Provide a button for viewing homepage | |
| Provide a switch for geolocation | |


# Event

### EventActivity
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays event Name | Administrator |
| Displays event description | Organizer |
| Displays event image | Attendee |
|  | BrowseEventActivity |

### BrowseEventFragment
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Displays a list of all available public events in the database. Accessible to all users| Event |
| Allows users to view the details of each event | EventActivity |
| Provides a search bar to filter through events | EventController |
| Displays delete button for organizers and administrators | |

### EventController
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Notify EventDB to create a new event | EventDB |
| Notify EventDB to update details of an existing event | UserController |
| Notify EventDB to update attendee list | |
| Notify EventDB to update its QRCode | |
| Notify EventDB to delete an event | |
| Gets a list of active events from EventDB for browsing | |
| Gets a list of attendees that has checked in to the event | |
| Gets the associated QRCode of an event | |
| Tells UserController to update its events list | |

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


# QRCode

### QRController
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Notify QRCodeDB to create a QRCode | QRCodeDB |
| Notify QRCodeDB to update a QRCode | EventController |
| Notify QRCodeDB to delete a QRCode | |
| Interacts with the QRCode scanning libraries | |
| Generate QR codes for new events | |
| Validate QR codes scanned by attendees|  |
| Get events associated with QRCode | |
| Sends QRCode to EventController for event creation |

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

### MapController
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Gets list of attendees from EventDB | EventDB |
| Gets geolocation data from UserDB | UserDB |
| Notifies UserDB to update geolocation data on check-ins | | 
| Automatically determines location of attendee on check-ins | |
| Converts geolocation of attendee check-ins into visual markers | |
| Integrates with external mapping and geolocation APIs or services | |
| Generates a map based on attendee check-in locations for display | |

### Map
| Responsibilities | Collaborators |
-------------------------------------------------------|--------------------|
| Verify presence of attendees using geolocation | Organizer |
| | Attendee |
