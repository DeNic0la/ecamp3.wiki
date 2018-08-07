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

## Camp

## Events

![Camp model](images/dom-camp.jpg)