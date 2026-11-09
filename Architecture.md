# Architecture

The X8's Linux processor runs the SIP endpoint in a container. The X8's Arduino microcontroller runs the digit-handling sketch. Both are inside the same unit.

```mermaid
flowchart LR
    Peer["SIP server and caller"] --- Ethernet["Ethernet primary"]
    Peer --- LTE["LTE backup"]
    Ethernet --- Client["Baresip on X8 Linux"]
    LTE --- Client
    Client --- Audio["USB headset"]
    Client <-->|"Digit events and replies"| Gateway["Python companion"]
    Gateway <-->|"MessagePack RPC"| Sketch["Arduino sketch on X8 M4"]
```

## Calls and digits

1. Baresip registers the SIP account and answers authorized incoming calls according to the account and PBX configuration.
2. The peer sends RFC 4733 digits as RTP events. The companion reads the start event and passes the keypad character to the Arduino sketch.
3. The sketch chooses whether to reply. In the included demo, it returns `5` for `*`. The companion submits that digit to Baresip for transmission on the active call.

| File | Responsibility |
| --- | --- |
| `VoipDtmf/VoipDtmf.ino` | Arduino RPC handler and demo reply |
| `gateway.py` | Route monitoring, Baresip supervision, and digit relay |
| `Dockerfile` | Linux runtime and dependencies |
| `config/accounts` | Example SIP account, auto-answer, and RTP event mode |
| `config/config` | Audio devices and loopback control interfaces |

## What happens when the network changes

NetworkManager chooses the route. The companion checks the IPv4 route to `PBX_IPV4` about every two seconds while Baresip is running. A change in interface, preferred source address, or gateway triggers a restart so the same SIP account can register on the new path. A call in progress can drop. Incoming calls resume once registration succeeds and the PBX can reach the unit over the new path.

The hardware handles the switch from mains power to the 18650 cell independently of the network switch. Test both events separately before testing them together.
