# Introduction
The user interface uses the metaphor of traffic lights to signify three different statuses:
* Green = ok, which means the user is likely not infected and should just follow the current recommendations in their area
* Yellow = exposed, which means that the user has been exposed. The status can be changed either manually by the user if they know that they have been exposed, or automatically by the system. The system status change takes place if the user was in the proximity of a person who has either tested positive or was exposed and has symptoms.
* Red = tested positive. This status change happens manually by the user.

The UI reflects the statuses as shown below:

![](https://github.com/covilights/Documentation/blob/master/App_screens/Statuses.png)

# Use cases and visual design
The current flows and visual design detail is documented in Figma. The same style should be used for further contributions.
https://www.figma.com/file/Ij9ViaAUBnmmsidQourBsC/COVID?node-id=0%3A1

The basic flows are available also as a prototype from Figma:
https://www.figma.com/file/Ij9ViaAUBnmmsidQourBsC/COVID?node-id=0%3A1

The use cases specified in the Figma are:
* First time use
* Change status manually
* Status changed based on exposure notification
* Change share proximity setting
* Share app

The following image shows the main steps of the first time use.

![](https://github.com/covilights/Documentation/blob/master/App_screens/FTU.png)

