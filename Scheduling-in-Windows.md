- Download the latest version of [condeco-cli-windows-x64.exe](https://github.com/fiddyschmitt/condeco-cli/releases/latest/download/condeco-cli-win-x64.exe)

- Open a Command Prompt

- Run `condeco-cli-window-x64.exe` which will create `config.ini`

- Open `config.ini` with a text editor and populate it.

- Run it again to confirm it finds the desired desks and attempts to book them, using the following command: `./condeco-cli-window-x64.exe --autobook`

- Create a scheduled task:
    - Start -> Task Scheduler
    - Click 'Create Task'
        - Name: Autobook Condeco
    - Triggers -> New
        - Click Weekly -> Sunday
        - Start: 11:58:00 PM
    - Actions -> New
        - Click 'Browse' and select the exe
        - Set the arguments to: `--autobook --wait-for-rollover 5 >> autobook.log`
        - Set 'Start in' to the exe's folder
        - Click OK
    - Click OK

--The `--wait-for-rollover 5` argument instructs the program to query the server continuously for 5 minutes for
the new booking window to open, and book immediately thereafter.