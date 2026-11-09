# Setup and Deployment

### 1. Assemble and flash

Fit the X8, modem, antennas, and data SIM according to Arduino's instructions for the Max Carrier and add-in modem. Connect Ethernet, USB audio, and the DC adapter. Fit a compatible battery for the backup test. [Max Carrier manual](https://docs.arduino.cc/tutorials/portenta-max-carrier/user-manual) · [Portenta X8 manual](https://docs.arduino.cc/tutorials/portenta-x8/user-manual) · [Pro 4G module](https://docs.arduino.cc/hardware/pro-4g-module/)

Open the main repository's `VoipDtmf/VoipDtmf.ino` in Arduino IDE, select **Portenta X8**, and upload it. The Linux image needs the `m4-proxy` service for the sketch's RPC connection. [Arduino RPC example](https://docs.arduino.cc/tutorials/portenta-x8/edge-ai-docker-container/)

### 2. Set up Ethernet and LTE

Activate the modem with the SIM provider's APN. Keep both connections active and give Ethernet a lower route metric so it is preferred. Use the actual profile names shown by `nmcli connection show`.

```sh
nmcli connection show
sudo nmcli connection modify "WIRED PROFILE" ipv4.route-metric 100
sudo nmcli connection modify "CELLULAR PROFILE" ipv4.route-metric 600 connection.autoconnect yes
```

Reconnect both profiles to apply the settings. Disconnect Wi-Fi during the test so the two intended paths are easy to verify. For an upstream outage while the Ethernet link stays up, enable and test NetworkManager's connectivity checking. A SIP server outage requires its own reachability policy. [NetworkManager connectivity settings](https://www.networkmanager.dev/docs/api/latest/NetworkManager.conf.html)

### 3. Configure SIP and run the container

Run the commands below on the X8 from the project root. Copy the example settings to a directory outside the repository and keep SIP credentials in that copy.

```sh
config_dir="$HOME/.config/portenta-voip"
install -d -m 700 "$config_dir"
install -m 600 config/accounts "$config_dir/accounts"
install -m 600 config/config "$config_dir/config"
```

Edit `"$config_dir/accounts"` with your SIP extension, registrar, and credentials. Use a test extension and restrict auto-answer to calls authorized by your PBX. The registrar must be reachable from both Ethernet and LTE. The included configuration assumes a stable IPv4 address and a test network that permits SIP and RTP without TLS or SRTP. [Baresip account settings](https://github.com/baresip/baresip/wiki/Accounts)

Replace `192.0.2.10` with the real IPv4 address of your registrar or outbound proxy.

```sh
sudo docker build -t portenta-voip .
sudo docker run -d --name portenta-voip --init --restart unless-stopped --network host \
  --device /dev/snd --mount "type=bind,source=$config_dir,target=/config" \
  -e PBX_IPV4=192.0.2.10 portenta-voip
sudo docker logs -f portenta-voip
```

If your USB audio device is missing from calls, set `audio_source`, `audio_player`, and `audio_alert` in the copied `config` file to the appropriate ALSA device and restart the container. If the image exposes the Arduino RPC proxy at a different address, add `-e M4_PROXY=ADDRESS` to the Docker command.
