```
mkdir ~/condeco
cd ~/condeco

--if using Linux
wget "https://github.com/fiddyschmitt/condeco-cli/releases/latest/download/condeco-cli-linux-x64"

--if using 32-bit RPI OS
wget "https://github.com/fiddyschmitt/condeco-cli/releases/latest/download/condeco-cli-linux-arm"

--if using 64-bit RPI OS
wget "https://github.com/fiddyschmitt/condeco-cli/releases/latest/download/condeco-cli-linux-arm64"

--make it executable
chmod +x condeco-cli-linux-x64

--run this to create config.ini
./condeco-cli-linux-x64

--populate config.ini

--confirm it finds the desired desks and attempts to book them, using the following command:
./condeco-cli-linux-x64 --autobook

--create a script file
nano autobook.sh

--add the following content
#!/bin/bash
cd "/home/smith/condeco"
./condeco-cli-linux-x64 --autobook --wait-for-rollover 5 >> cron.log 2>&1

--make it executable
chmod +x ./autobook.sh

--create a cron job which runs every Sunday at 11:58 PM:
crontab -e

--Add the following line at the bottom of the file (full paths are required):
58 23 * * 0 "/home/smith/condeco/autobook.sh"

--The "--wait-for-rollover 5" argument instructs the program to query the server continuously for 5 minutes for
the new booking window to open, and book immediately thereafter.

```