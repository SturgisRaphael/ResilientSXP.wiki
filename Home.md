# Welcome to the ResilientSXP wiki!

_The ResilientSXP Wiki page will help you understand the implementation of the Resilient Module on the SXP Project._

# Secure eXchange Protocol:

The SXP software is a P2P client on which everyone can: create a profile, publish offers, make requests etc. This project is divided into 6 very independent modules. Our project group is working on the resilience module.

# Resilience: 

In computer science, resilience is the ability of a system to continue operating in the event of a breakdown or extreme stress

Say I am a regular user of SXP and I publish several offers and demands. But then I shut down my computer. Is everything gone invisible to the rest of the network? Worse, say that I loose my computer. Is everything lost forever?
The module resilience is used by **controller/manager/**ResilienceManagerDecorator in order to enforce replication mecanisms, so that this does not happen.
User profiles, their items, and all other entities should be replicated at all times.

## Contact us:
> STURGIS Raphael : raphael.sturgis@etu-univ.amu.fr

> FORWARD Joël : joel.forward@etu-univ.amu.fr

> VARIN Victor : victor.varin@etu-univ.amu.fr

> AYARI Makrame : makrame.ayari@etu-univ.amu.fr


