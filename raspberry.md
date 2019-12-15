## SD Card

- to enable SSH, put `ssh` file in to boot (FAT32 partition on SD card)
- to connect to Wi-Fi, add file `wpa_supplicant.conf` (for buster):

```
country=CZ
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
network={
    ssid="YOUR_NETWORK_NAME"
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
}
```