Welcome to the jetbot wiki!

### WiFi Setup

1. Connect the Jetson Nano to a monitor, keyboard, and mouse.
1. Turn on the Jetson Nano and login
1. Open a terminal (keyboard shortcut: CTRL+ALT+T) and use the following command to connect to WiFi:

```sudo nmcli device wifi connect <SSID> password <PASSWORD>```

Replace <SSID> with the name of your network, and <PASSWORD> with the password. If there is no password needed, simply use
```sudo nmcli device wifi connect <SSID>```
