# Welcome to the ResilientSXP wiki!

_The ResilientSXP Wiki page will help you to understand the implementation of the Resilient Module on the SXP Project._

# Secure eXchange Protocol:

The SXP software (https://github.com/pja35/SXP/wiki) is a P2P client on which everyone can: create a profile, publish offers, make requests etc. This project is divided into 6 very independent modules. Our project group is working on the resilience module.

# Resilience: 

In computer science, resilience is the ability of a system to continue operating in the event of a breakdown or extreme stress.

Say I am a regular user of SXP and I publish several offers and demands. But then I shut down my computer. Is everything gone invisible to the rest of the network? Worse, say that I loose my computer.

## Method:
Our strategy is to create a save, then send this save into a string format to a peer who will save it in a file.
Once you request your save, all the peers that have a copy will send it back to you.
Once you receive all the saves, you will find the most recent one and load it.

## Problems with this method:
Saving files will lead to many security issues, it does not provide any resilience after the disconnection of the user, it only allows the user to get his data back and it is not what is expected by the sxp project.


## Contact us:
> STURGIS Raphael - raphael.sturgis@etu-univ.amu.fr

> FORWARD Joël - joel.forward@etu-univ.amu.fr

> VARIN Victor - victor.varin@etu-univ.amu.fr

> AYARI Makrame - makrame.ayari@etu-univ.amu.fr


