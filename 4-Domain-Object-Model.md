##  User (Auth)
[Edit UML diagram](https://yuml.me/diagram/plain;scale:80/class/edit/[User%7Bbg:green%7D]++%20-%20*%20[UserIdentity],%20[User]++%20-%200..1%20[Login],%20[User]++trustedMailAddress%200..1[MailAddress],%20[User]++untrustedMailAddress%200..1[MailAddress],)

![User Auth](https://yuml.me/diagram/plain;scale:80/class/[User%7Bbg:green%7D]++%20-%20*%20[UserIdentity],%20[User]++%20-%200..1%20[Login],%20[User]++trustedMailAddress%200..1[MailAddress],%20[User]++untrustedMailAddress%200..1[MailAddress],)

| Entity| Description |
| ------------- | ------------- |
| `User` | ... |
| `Login`| ... |

<!-- yUML code
    [User{bg:green}]++ - * [UserIdentity],
    [User]++ - 0..1 [Login]
    [User]++trustedMailAddress 0..1[MailAddress],
    [User]++untrustedMailAddress 0..1[MailAddress],
-->

## User & Groups
[Edit UML diagram](https://yuml.me/edit/7a803291)

![User and Groups](http://yuml.me/7a803291.png)

<!-- yUML code
    [Camp]createdCamps *-creator [User],

    [Camp] *ownedCamps - owner<> [AbstractCampOwner],
    [AbstractCampOwner]^[User],
    [AbstractCampOwner]^[Group],

    [Camp{bg:green}]++ - *[CampCollaboration],
    [CampCollaboration] *- ++[User{bg:green}],

    [Organization]++ - *[Group{bg:green}],
    [Organization]++ - *[CampType],

    [Group]<>parent - children *[Group],

    [Group]++ - *[GroupMembership],
    [User]++ - *[GroupMembership]
-->

## Camp
[Edit UML diagram](http://yuml.me/edit/980d3076)

![Camp](http://yuml.me/980d3076.png)

<!-- yUML code
    [Camp{bg:green}]* - >[CampType],
    [Camp]++ - *[Period],
    [Camp]++ - *[EventCategory],
    [Camp]++  - *[Event],
    [Period]++ - 1..*[Day]

    [Period]++ - *[EventInstance],
    [Event]++ - *[EventInstance],

    [Event]*->[EventCategory],
-->
## Events
[Edit UML diagram](http://yuml.me/edit/6a267d22)

![Events](http://yuml.me/6a267d22.png)

<!-- yUML code
    [CampType] *- *[EventType],
    [EventType]++ - *[EventTypePlugin],
    [EventTypePlugin]*- >[Plugin],

    [EventType]++ - *[EventTemplate],
    [Medium]<-*[EventTemplate],
    [EventTemplate]++-*[EventTemplateContainer],
    [EventTemplateContainer]*-++[EventTypePlugin],

    [CampType] <-*[Camp{bg:orange}]*,
    [Camp]++ - *[EventCategory{bg:orange}],
    [Camp]++  - *[Event],
    [Event]++ - *[EventPlugin{bg:orange}],

    [EventCategory]<-*[Event{bg:green}],
    [EventType]<-*[EventCategory],
    [EventTypePlugin]<-*[EventPlugin],

    [EventPlugin]^[Plugin.Storyboard{bg:orange}],
    [EventPlugin]^[Plugin.Textarea{bg:orange}]
-->

## deprecated (to be removed)
![Camp model](images/dom-camp.jpg)