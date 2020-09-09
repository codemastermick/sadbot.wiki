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