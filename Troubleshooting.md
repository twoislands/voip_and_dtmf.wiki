# Troubleshooting

Run diagnostics on the Portenta X8. Replace the example address with the same IPv4 address used for `PBX_IPV4`.

```sh
sudo docker logs --tail 100 portenta-voip
nmcli connection show --active
ip -4 route get 192.0.2.10
```

| Symptom | What to check |
| --- | --- |
| SIP registration fails on both paths | Confirm the registrar, extension, credentials, and transport in the runtime `accounts` file. Check that the server is reachable from the X8. |
| Ethernet unplugged, but no LTE route appears | Check the SIM, APN, antennas, modem state, and active cellular profile. Test LTE data by itself before testing failover. |
| Router loses Internet, but Ethernet stays preferred | Check NetworkManager connectivity settings. A cable can remain linked while the upstream connection is down. Verify that the route to the SIP server actually changes. |
| Account registers over LTE, but calls or audio fail | Check the PBX's inbound contact routing, NAT traversal, and RTP media anchoring over the cellular connection. |
| Call connects, but keypad input is missing | Configure the peer and PBX for RTP Events or RFC 4733. Inspect the SDP for `telephone-event` and check for RTP event packets. |
| Log shows an incoming `*` but no reply | Look for `Arduino sketch RPC failed`. Confirm the sketch is running, the `m4-proxy` service is available, and the container can reach its configured address on port 5001. |
| Log shows a submitted reply, but the caller sees nothing | Verify transmission with a PBX trace or Wireshark's `rtpevent` filter. The submission log confirms the command reached the local send path. |
| Call connects, but voice is missing | Check the USB audio device and `/dev/snd` container mapping. Match the ALSA source and player in the runtime `config` file. |
| Unit resets when mains power is removed | Check battery charge, fit, polarity, and discharge capability. Repeat the test while the LTE modem is transmitting and watch for a reboot. |

When recording a fault, note the active route, registration result, call direction, digit sent, and the matching log entries. Keep SIP credentials out of shared logs and wiki pages.
