```
mkdir ~/condeco
cd ~/condeco

--if using 32-bit RPI OS
wget "https://github.com/fiddyschmitt/condeco-cli/releases/latest/download/condeco-cli-linux-arm"

--if using 64-bit RPI OS
wget "https://github.com/fiddyschmitt/condeco-cli/releases/latest/download/condeco-cli-linux-arm64"

--make it executable
chmod +x condeco-cli-linux-arm

--run this to create config.ini
./condeco-cli-linux-arm

--populate config.ini

--create a script with the following content
`#!/bin/bash
cd "/home/smith/condeco"
./condeco-cli-linux-arm" --autobook >> cron.log 2>&1

--make it executable
chmod +x ./autobook.sh

--confirm it finds the desired desks and attempts to book them, using the following command:
./autobook.sh

--to create a cron job which runs every Monday at 12:01 AM:
crontab -e

--Add the following line at the bottom of the file (full paths are required):
1 0 * * 1 "/home/smith/condeco/autobook.sh"
```