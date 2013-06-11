# Protocol

* Move to a more "generic" container message.
 * Message should have a type, a timestamp and a variable length data buffer

                             GenericMesssage
                                    |
                         -----------|------------
                         |                       |
                    CANMessage                ProtoXMessage
                         |
                    NETV_MESSAGE


* Modules need to represent which kind of protocol they support
 * Double click on a module should offer multiple/selectable view ?

* Use of Google's brotobuf for message serialization?

* (Avoid?) Confusion between protocol & transport medium.

* Drivers will determine which protocol they support? 

* Bus viewer / module viewer
