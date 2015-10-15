## Network Message Model
Please add to this list of message types to be sent between the various modules: clients, server, database, payments, scheduling.
* NetworkMessage
 * DataRequestMessage - Request data objects from the database.
 * DataResponseMessage - Send requested data object back to requestor.
 * ScheduleMessage - 
 * ChatMessage



## OpenID login
* [Libraries available.](http://openid.net/developers/libraries/)

## Live chat
Live chat will feature fully editable text and document transfers. Files and chat will be fully encrypted with AES 256 (Luke will do this) and will feature some kind of handoff system between the client in the server if both ends agree. So, instead of communicating through the server, you can communicate directly with the other person.

## Proposed Network Data Transfer
[{8 bit ID(Dynamic)}|{8 bit time}|{message queue #, 16 bits}| Data(Variant)]

This would be a UDP-style data transfer that I'm proposing. It allows for API entension through a negative time passage, as well as in-order messaging like TCP.

## Asynchronous messages
Email notifications from the server to a users profile email.


## JDBC
* Derby library includes a JDBC driver.

## XML
* Parser for XML/JSON object serialization
* *We(as in all groups) should get a plan together for the XML schema that is going to be passed from client to server and server to client* **Homeowner UI**