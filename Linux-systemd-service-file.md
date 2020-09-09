To get this running on a modern Linux distro that uses systemd, I personally use the below script to manage the bot. Place the bot's code at **/srv/sadbot** and install this to your local systemd service script folder (on Ubuntu, that is **/lib/systemd/system/**). Now once you run `systemctl daemon-reload` to pick up the new script, you will be able to manage the bot as a system service.

Last thing you should do is run `systemctl enable sadbot` to allow the bot to start at boot time, and then finally run `systemctl start sadbot` to actually start the bot listening for the first time (if you run the enable command this will not be required unless you are doing manual service management)

```
[Unit]
Description=Sadbot
After=network.target
[Service]
User=root
WorkingDirectory=/srv/sadbot
ExecStart=/root/.nvm/versions/node/v12.18.3/bin/node app.js
Restart=always
RestartSec=500ms
StartLimitInterval=0
[Install]
WantedBy=multi-user.target
```