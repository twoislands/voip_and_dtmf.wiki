# Portenta X8 VoIP and DTMF

This project uses an Arduino Portenta X8 as a standalone SIP endpoint. It answers calls and exchanges RFC 4733 keypad events. The Max Carrier provides wired Ethernet and battery backup. The LTE modem supplies a second data path for the same SIP account.

**Prototype status** — The Python event parser has been checked. The assembled unit still needs validation for calls, modem failover, and battery switchover.

1. [[Hardware and Costs|Hardware-and-Costs]] lists the parts and Patras budget.
2. [[Setup and Deployment|Setup-and-Deployment]] takes the unit from assembly to SIP registration.
3. [[Architecture]] explains the route selection, call handling, and digit path.
4. [[Bench Tests|Bench-Tests]] defines what to check before relying on the unit.
5. [[Troubleshooting]] helps isolate problems from the logs and network state.
