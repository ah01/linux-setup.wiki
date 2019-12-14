## Paths

* `/lib/systemd/system` - where applications put their units, do not edit here (copy to etc and edit there)
* `/etc/systemd/system` - where to put edited and custom units

## Sample

```
[Unit]
Description=<description>
After=network.target

[Service]
ExecStart=/usr/bin/npm start
WorkingDirectory=/opt/zigbee2mqtt
StandardOutput=inherit
StandardError=inherit
Restart=always
User=pi

[Install]
WantedBy=multi-user.target
```



## Ref

* https://www.freedesktop.org/software/systemd/man/systemd.service.html
* https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files