On this page, a rough overview of the entity model is given. For better readability, the model was split into several sections. Each section shows the association model and provides a short description of each entity. For detailed documentation, please check the documentation provided in the source code of each entity class: https://github.com/ecamp/ecamp3/tree/devel/backend/module/eCampCore/src/Entity

If you are not familiar with UML class diagram notation, check out any of the public available documentation on UML, e.g.
- https://en.wikipedia.org/wiki/Class_diagram
- https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-aggregation-vs-composition/

##  User (Auth)
[Edit UML diagram](http://yuml.me/edit/291ab6e3)

![User Auth](http://yuml.me/291ab6e3.png)

| Entity| Description |
| ------------- | ------------- |
| `User` | List of all users, including active users with an own login and inactive users (i.e. pending invitations) |
| `MailAddress`| Used to control verification of users' email addresses. |
| `Login` | Stores users' login credentials (e.g. password - yes, hashed and salted) |
| `UserIdentity` | Used to register any 3rd party authentication providers (e.g. Google, Facebook, etc.) |

<!-- yUML code
    [User{bg:green}]++ - * [UserIdentity],
    [User]++ - 0..1 [Login]
    [User]++trustedMailAddress - 0..1 > [MailAddress],
    [User]++untrustedMailAddress - 0..1 >[MailAddress],
-->

## User & Groups
> :warning: Careful: This section is outdated and will be updated soon...

[Edit UML diagram](http://yuml.me/edit/4704d84c)

![User and Groups](https://yuml.me/4704d84c.jpg)

| Entity| Description |
| ------------- | ------------- |
| `Group` | List of all groups (=einzelne Pfadiabteilungen oder andere lokale Vereine). The list is organized in a tree structure (parent/children associations), with a few nodes on the top (=Dachverbände wie PBS) |
| `GroupMembership`| Users can have different roles (e.g. member, manager) in groups trough the `GroupMembership` link table. |
| `Organization` |  List of all major participating associations (=Dachverbände) |
| `Camp` | List of all camps (incl. courses). Camps are connected to users in multiple ways: Each camp has a creator (`User`); Each camp has an owner (`User` or `Group` trough `AbstractCampOwner`); Each camp can have multiple users collaborating trough `CampCollaboration` | 
| `AbstractCampOwner` | Generalization class to ensure that both users and groups have the capability to own a camp. Only 1 party can own a camp at any given time. |
| `CampCollaboration` | Link table to allow collaboration of users in camps with different roles. |
| `CampType` | Registry for available/selectable camp types. Each camp type belongs exclusively to 1 organization and can control the behavior as well as look & feel of the camp. _Examples: Pfadilager mit J+S, Pfadilager ohne J+S, Aufbaukurs Wolfstufe, etc.  | 

<!-- yUML code
    [Camp]createdCamps *-creator [User],

    [Camp] *ownedCamps - owner<> [AbstractCampOwner],
    [AbstractCampOwner]^[User],
    [AbstractCampOwner]^[Group],

    [Camp{bg:green}]++ - *[CampCollaboration],
    [CampCollaboration] *- ++[User{bg:green}],

    [Organization]< - *[Group{bg:green}],
    [Organization]++ - *[CampType],

    [Camp]* - >[CampType],

    [Group]++parent - children *[Group],

    [Group]++ - *[GroupMembership],
    [User]++ - *[GroupMembership]
-->

## Camp
> :warning: Careful: This section is outdated and will be updated soon...

[Edit UML diagram](http://yuml.me/edit/6339528a)

![Camp](http://yuml.me/6339528a.png)

| Entity| Description |
| ------------- | ------------- |
| `Period` | A camp can consist of different periods (=Teillager). These periods may currently not overlap, so they must be distinct (z.B. Vorlager und Hauptlager). Most camps will have 1 single period.  |
| `Day`| Uses to store information connected to a single Day (e.g. Tageschef ) |
| `Activity` | Starting point for all content connected with a single activity (=Lager-/Kursblock). Note that the timing of an activity is not included in this entity but in ScheduleEntry. |
| `ScheduleEntry` | Responsible for the timing of activities. This allows the same activity to occur multiple times within the same camp without the need to hardcopy the content.   |
| `ActivityCategory` | Categorization of activities incl. color coding and adjustment of behavior and look&feel of the activity. _Examples: Essen, Lagersport, Leitersitzung, etc._ |

When a new `Camp` is created, it consists of a minimum of 1 `Period`, multiple `Days` (based on the duration of the `Period`) and a set of standard `ActivityCategories` (based on the selection of `CampType`). 

<!-- yUML code
    [Camp{bg:green}]* - >[CampType],
    [Camp]++ - *[Period],
    [Camp]++ - *[ActivityCategory],
    [Camp]++  - *[Activity],
    [Period]++ - 1..*[Day]

    [Period]<> - *[ScheduleEntry],
    [Activity]++ - *[ScheduleEntry],

    [Activity]*->[ActivityCategory],
-->
## Activities
> :warning: Careful: This section is outdated and will be updated soon...

[Edit UML diagram](http://yuml.me/edit/a58840bb)

![Activities](http://yuml.me/a58840bb.png)

### Master data (grey)
> :warning: Careful: This section is outdated and will be updated soon...

For `CampType` definition see above.

| Entity | Description |
| ------------- | ------------- |
| `ActivityType` | Master registry for different types of activities. This is the starting point for the definition of behavior as well as look & feel of an activity including the definition of what types of content (=ContentType) can be part of the activity. The association to `CampType` specified, which `ActivityTypes` are allowed in a given `Camp`. _Examples: Lagersportblock J+S, Ausbildungsblock PBS, Block ohne Detailinhalt, etc._   |
| `ContentType`| Master registry for all content types for activities. _Examples: Storyboard (specialized content), Text field (a general content type that can be used multiple times within the same activity)._  |
| `ActivityTypeContentType` | Link table to specify which content types can be part of which activity types (not shown in diagram)  |

### Camp specific (colored)
> :warning: Careful: This section is outdated and will be updated soon...

For `Camp`, `ActivityCategory` and `Activity` definition see above. Note that `Activity` is connected to a specific `ActivityType` trough `ActivityCategory`. The set of selectable `ActivityTypes` for a `ActivityCategory` is specified trough the `CampType`.

| Entity | Description |
| ------------- | ------------- |
| `ActivityContent` | List of actual `ContentType` instances within the current `Activity`. For every instance of `ContentType`, multiple instances of `ActivityContent` can exist if the configuration allows so. Example: An activity can have multiple actual hiking plans (=Marschzeitberechnungen) which translates to multiple instances of `ActivityContent` but only 1 single entry in `ContentType`. |
| `ContentType.Storyboard`, `ContentType.Textarea` | Actual content. Depending on the complexity of the content type, this can consist of 1 or multiple tables. The structure is encapsulated and only known to the content type strategy. The only commonality is a link to the corresponding `ActivityContent` entity. |

When a new `Activity` is created, it consists of min. 1 `ScheduleEntry` (date/time and link to `Period`) and a set of default `ActivityContents` based on the selected `ActivityType`.

<!-- yUML code
[CampType] *- *[ActivityType]
[ActivityType]*-*[ContentType]

[CampType] <-*[Camp{bg:orange}]
[Camp]++ - *[ActivityCategory{bg:orange}]
[ActivityCategory{bg:orange}]<-*[Activity{bg:green}]
[Camp]++  - *[Activity{bg:green}]

[ActivityType]<-*[ActivityCategory]

[Activity]++ - *[ActivityContent{bg:orange}]
[ContentType]<-*[ActivityContent]

[ActivityContent]^[ContentType.Storyboard{bg:orange}]
[ActivityContent]^[ContentType.SingleText{bg:orange}]
-->
