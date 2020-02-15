- [Server-sent packets](#server-sent-packets)
- [Client-sent packets](#client-sent-packets)
- [Packets sent by both](#packets-sent-by-both)

# Server-sent packets


# Client-sent packets

## ClientConnect

- **ID:** 0
- **State:** Game

This packet is sent from a client trying to connect to a server.

| Field name | Field type | Notes                                                |
| ---------- | ---------- | ---------------------------------------------------- |
| UDP port   | u16        |                                                      |

## ClientDisconnect

- **ID:** 1
- **State:** Game

This packet is sent from a client trying to disconnect from a server.

# Packets sent by both
