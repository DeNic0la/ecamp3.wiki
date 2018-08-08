On this page, a rough overview of the entity model is given. For better readability, the model was splitted into several sections. Each sections shows the association model and provides a short description for each entity. For a detailed documentation, please check the documentation provided in the source code of each entity class: https://github.com/ecamp/ecamp3/tree/devel/module/eCampCore/src/Entity

If you are not familiar with UML class diagram notation, check out any of the public available documentation on UML, e.g.
- https://en.wikipedia.org/wiki/Class_diagram
- https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-aggregation-vs-composition/

##  User (Auth)
[Edit UML diagram](https://yuml.me/diagram/plain;scale:80/class/edit/[User%7Bbg:green%7D]++%20-%20*%20[UserIdentity],%20[User]++%20-%200..1%20[Login],%20[User]++trustedMailAddress%200..1[MailAddress],%20[User]++untrustedMailAddress%200..1[MailAddress],)

![User Auth](https://yuml.me/diagram/plain;scale:80/class/[User%7Bbg:green%7D]++%20-%20*%20[UserIdentity],%20[User]++%20-%200..1%20[Login],%20[User]++trustedMailAddress%200..1[MailAddress],%20[User]++untrustedMailAddress%200..1[MailAddress],)

| Entity| Description |
| ------------- | ------------- |
| `User` | List of all users, including active users with an own login and inactive users (i.e. pending invitations) |
| `MailAddress`| Used to control verification of users's email addresses. :question: _Do we really need this in a seperate entity?_|
| `Login` | Stores users's login credentials (e.g. password - yes, hashed and salted) |
| `UserIdentity` | Used to register any 3rd party authentication providers (e.g. Google, Facebook, etc.) |

<!-- yUML code
    [User{bg:green}]++ - * [UserIdentity],
    [User]++ - 0..1 [Login]
    [User]++trustedMailAddress 0..1[MailAddress],
    [User]++untrustedMailAddress 0..1[MailAddress],
-->

## User & Groups
[Edit UML diagram](https://yuml.me/edit/d93bcbe0)

![User and Groups](http://yuml.me/d93bcbe0.png)

| Entity| Description |
| ------------- | ------------- |
| `Group` | List of all groups (=einzelne Pfadiabteilungen oder andere lokale Vereine). The list is organized in a tree structure (parent/children assocatiations), with a few nodes on the top (=Dachverbände wie PBS) |
| `GroupMembership`| Users can have different roles (e.g. member, manager) in groups trough the `GroupMembership` link table. |
| `Organization` |  List of all major participating associations (=Dachverbände) :question: _Do we really need this in a seperate entity? Couldn't this be solved already trough the `Group` entity?_ |
| `Camp` | List of all camps (incl. courses). Camps are connected to users in multiple ways: Each camp has a creator (`User`); Each camp has an owner (`User` or `Group` trough `AbstractCampOwner`); Each camp can have multiple users collaborating trough `CampCollaboration` | 
| `AbstractCampOwner` | Generalization class to ensure that both users and groups have the capabiltiy to own a camp. Only 1 party can own a camp at any given time. |
| `CampCollaboration` | Link table to allow collaboration of users in camps with different roles. |
| `CampType` | Registry for available/selectable camp types. Each camp type belongs exclusively to 1 organization and can control the behavior as well as look & feel of the camp. _Examples: Pfadilager mit J+S, Pfadilager ohne J+S, Aufbaukurs Wolfstufe, etc._ :question: _Would a N:N relationship with organization make more sense to reuse camp types in various organizations?_  | 

<!-- yUML code
    [Camp]createdCamps *-creator [User],

    [Camp] *ownedCamps - owner<> [AbstractCampOwner],
    [AbstractCampOwner]^[User],
    [AbstractCampOwner]^[Group],

    [Camp{bg:green}]++ - *[CampCollaboration],
    [CampCollaboration] *- ++[User{bg:green}],

    [Organization]++ - *[Group{bg:green}],
    [Organization]++ - *[CampType],

    [Camp]* - >[CampType],

    [Group]<>parent - children *[Group],

    [Group]++ - *[GroupMembership],
    [User]++ - *[GroupMembership]
-->

## Camp
[Edit UML diagram](http://yuml.me/edit/980d3076)

![Camp](http://yuml.me/980d3076.png)

| Entity| Description |
| ------------- | ------------- |
| `Period` | A camp can consist of different periods (=Teillager). These periods can be overlapping (=parallel laufende Lager) or be distinct (z.B. Vorlager und Hauptlager). Most camps will have 1 single period.  |
| `Day`| Uses to store information connected to a single Day (e.g. Tageschef ) |
| `Event` | Starting point for all content connected with a single event (=Lager-/Kursblock). Note that the timing of an event is not included in this entity but in EventInstance. |
| `EventInstance` | Responsible for the timing of events. This allows the same event to occur multiple times within the same camp without the need to hardcopy the content.   |
| `EventCategory` | Categorization of events incl. color coding and adjustment of behavior and look&feel of the event. _Examples: Essen, Lagersport, Leitersitzung, etc._ |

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

### Master data (grey)
For `CampType` definition see above.

| Entity | Description |
| ------------- | ------------- |
| `EventType` | Master registry for different types of events. This is the starting point for definition of behavior as well as look & feel of an event including the definition of what types of content (=Plugin) can be part of the event. The association to `CampType` specified, which `EventTypes` are allowed in a given `Camp`. _Examples: Lagersportblock J+S, Ausbildungsblock PBS, Block ohne Detailinhalt, etc._   |
| `Plugin`| Master registry for all content plugins for events. _Examples: Storyboard (specialized plugin), Textarea (general plugin that can be used multiple times within the same event)._  |
| `EventTypePlugin` | Link table to specify which plugins can be part of which event types. This can also inlude configuration, e.g. renaming the general Textarea plugin to a "Aim plugin".  |
| `Medium` | Master registry for different output media. _Example: web, mobile, print_  :question: _Do we really need this in a seperate entity? Couldn't this be a string constant in the `EventTemplate` entity?_  |
| `EventTemplate` | **[Experimental: Might change in future]** Specifies the actual look & feel of an `EventType` including the link to the HTML/Twig template. Normally, a `EventType` has 1 `EventTemplate` for each `Medium` |
| `EventTemplateContainer` | **[Experimental: Might change in future]** Link table to physically arrange `EventPlugins` on the `EventTemplate` (placement, sorting, etc.) |

### Camp specific (colored)
For `Camp`, `EventCategory` and `Event` definition see above. Note that `Event` is connected to a specific `EventType` trough `EventCategory`. The set of selectable `EventTypes` for a `EventCategory` is specified trough the `CampType`.

| Entity | Description |
| ------------- | ------------- |
| `EventPlugin` | List of actual `Plugin` instances withing the current `Event`. For every instance of `EventTypePlugin`, multiple instances of `EventPlugin` can exists if the configuration allows so. Example: An event can have multiple actual hiking plans (=Marschzeitberechnungen) which translates to multiple instances of `EventPlugin` but only 1 single configuration in `EventTypePlugin`. |
| `Plugin.Storyboard`, `Plugin.Textarea` | Actual content of the content plugin. Depending on the complexity of the plugin, this can consist of 1 or multiple tables. The structure is encapsuled and only known to the plugin strategy. The only commonality is a link to the corresponding `EventPlugin` entity. |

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