# Role:
The aim of this module is for users to gain access to the public data of any other user whether its publisher is online or offline. A user should also be able to retrieve its personal data on any device.


This module should provide a way to store all local user data in a save and send it to 
five other peers. For security purposes, a save has to be encrypted before being sent
and decrypted upon receival. 
 

# Api:
The current subpackage contains the interface Save. It should be used for any kind of resilient data. 

# Factory:
SaveFactory creates a save of all user data such as items, contracts and messages.
SaveFileManager enables a save to be exported into a file.

# Implementation:
Some classes in this subpackage are decorators. Any kind of data wished to be resilient has its own decorator class which is an extension of SaveDecorator.
SaveFileManager takes a save and a file path and loads the save's content into the given file.

Here are UML diagrams of the current Resilience module :

![](https://image.ibb.co/gYhhL6/decorator5.png)

![](https://image.ibb.co/mibTA6/decorator31.png)