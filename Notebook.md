# Protocol

* Move to a more generic container for "generic" message.
 * Message should have a type, a timestamp and a variable length data buffer

                             GenericMesssage
                                    |
                         -----------|------------
                         |                       |
                    CANMessage                ProtoXMessage
                         |
                    NETV_MESSAGE