```
mkdir ~/condeco
cd ~/condeco

--if using 32-bit RPI OS
wget "https://github.com/fiddyschmitt/condeco-cli/releases/latest/download/condeco-cli-linux-arm"

--if using 64-bit RPI OS
wget "https://github.com/fiddyschmitt/condeco-cli/releases/latest/download/condeco-cli-linux-arm64"

--make the program executable
chmod +x condeco-cli-linux-arm

--run this to create config.ini
./condeco-cli-linux-arm

--populate config.ini

--confirm it finds the desired desks and attempts to book them, using the following command:
./condeco-cli-linux-arm --autobook

--to create a cron job which runs every Monday at 12:01 AM:
crontab -e

--Add the following line at the bottom of the file (full paths are required):
1 0 * * 1 "/home/smith/condeco/condeco-cli-linux-arm" --autobook --config "/home/smith/condeco/config.ini" >> "/home/smith/condeco/cron.log" 2>&1
```