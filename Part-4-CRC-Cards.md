CRC Cards changed to markdown.
## Profile
| Responsibilities | Collaborators |
| --- | ----------- |
| Represents a User | |
| Inherited by Admin, Organizer, and Entrant | |
## WaitList
| Responsibilities | Collaborators |
| --- | ----------- |
| Stores all Profiles interested in attending an Event | Profile |
## ParticipantList
| Responsibilities | Collaborators |
| --- | ----------- |
| Stores all Profiles attending an Event | Profile |
## Entrant
| Responsibilities | Collaborators |
| --- | ----------- |
| Able to sign up for Event | Event |
| Able to enable/disable notifications about lottery result | WaitList |
| Able to remain on the WaitList if they did not win lottery | FirebaseService |
| Able to enable/disable notifications from Administrators and Organizers | ParticipationList |
| Able to accept/reject invitation to Event | NotificationSystem |
## Administrator
| Responsibilities | Collaborators |
| --- | ----------- |
| Add Entrant to Waitlist and ParticipantList from login/register page | ParticipantList |
|  | WaitList |
|  | Entrant |
## Location
| Responsibilities | Collaborators |
| --- | ----------- |
| Represent a community center that an Event is held at| Attendee |
| Verify location of users signing up for Events | |
| Ensure location rules are met (if any)| |
## Event 
| Responsibilities | Collaborators |
| --- | ----------- |
| Generate QRCode on creation that links to event description  | WaitList|
| Represent an Event that a Entrant can sign up for | ParticipantList |
| Have a Location it is held at | qrCode |
| Have a StartTime | Location |
| Have a Waitlist and ParticipantList | Organizer
| Have a Deadline for registering for WaitList| |
| Have an Organizer, that is able to take action on the Waitlist and ParticipantList| |
## qrCode
| Responsibilities | Collaborators |
| --- | ----------- |
| Leads to an Event | Event |
## EventPoster
| Responsibilities | Collaborators |
| --- | ----------- |
| Contains the poster uploaded by an Organizer to an Event | Event |
## FirebaseService
| Responsibilities | Collaborators |
| --- | ----------- |
| Store event details, attendee lists, and updates in firebase | Organizer |
| handle real time check in status updates | Event |
| | Entrant|
| | EventPoster|
## NotificationSystem
| Responsibilities | Collaborators |
| --- | ----------- |
| Send notifications to Entrants about lottery results, invitaions, and event updates | Entrant |
| manage subcriptions preferences for notifications | Administrator |
| handle Push Notifications using Firebase | Organizer |
| | FirebaseService |
| | Event |
## CancelledList
| Responsibilities | Collaborators |
| --- | ----------- |
| store profiles of Entrants who cancled their participation in an Event | Profile |
| Allow organizer to view the list of canceld participants | |
| Update cancled list when entrants cancle their spot| |
| Send notifications to cancled Entrants| |
## EventList
| Responsibilities | Collaborators |
| --- | ----------- |
| interface for the events | Event |
