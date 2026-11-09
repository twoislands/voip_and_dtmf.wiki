# Bench Tests

Start on Ethernet with mains power connected. Record the call result and selected network route before removing either connection.

| Test | Expected result |
| --- | --- |
| Call the SIP extension from a softphone set to RTP Events. | The unit answers and passes audio in both directions. |
| Press `5` twice with a pause, then press `*`. | The log shows two received `5` digits and one `*`. The PBX or an RTP capture shows the unit sending one `5` in reply. |
| Unplug Ethernet, then reconnect it after a successful LTE call. | The same account registers over LTE, then returns to Ethernet. Place a new call and repeat the DTMF test after each switch. |
| Unplug the mains adapter during an LTE call. | The unit stays powered on battery. Measure runtime under load and check charging after restoring mains. |
| Reboot the unit. | The container starts and the extension registers without a PC attached. |

An active call can drop when the SIP client restarts during a network change. The internal battery powers the unit itself. A local router or PBX needs its own backup power if it must stay reachable during an outage.

Record the firmware image, PBX, LTE provider, battery capacity, and observed runtime with the test results.
