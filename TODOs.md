# Send save files:

Sending synchronised messages containing the file save between two peers.

# Encrypt/Decrypt:

An encryption and decryption method for the save files need further development using the crypt module.

# Find five peers:

We need to find five peers, in order to send them an encrypted save of all data of a user.
There are several strategies that may be implemented. For instance, we could choose the peers who are the most frequently online. So, these peers are less likely to be offline for a long period of time. 

# Implementation in GUI:

Create an interface to create a save manually and load a save from the network.

# Improve the Fiability of the code

The read functions (and Parse...) in the save class are not tolerant of badly Formated Files. These kind of files will cause the program to crash.

# Implementation of automatic transmission of saves:

Create a save on a regular basis and transmit it on the network.
