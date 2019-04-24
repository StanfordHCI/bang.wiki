On our production servers, launching Bang with a conscript for a particular port looks something like this: 
```PowerShell
0 13,16,19 * * * cd bang && kill $(ps aux | grep '[h]ttps://c01.dmorina.com/' | awk '{print $2}') >> c01.log 2>&1
30 14,17,20 * * * cd bang && kill $(ps aux | grep '[h]ttps://c01.dmorina.com/' | awk '{print $2}') >> c01.log 2>&1
1 13,16,19 * * * cd bang && /usr/bin/node server.js --port=3001 --url=https://c01.dmorina.com/ --condition=treatment >> c01.log 2>&1
31 14,17,20 * * * cd bang && /usr/bin/node server.js --port=3001 --url=https://c01.dmorina.com/ --condition=treatment >> c01.log 2>&1
```
The first two lines kill a previous run, to make sure that the next one doesn't clash on the port.
The second two lines launch bang at the target port. Notice that one "kill" line and one "run" line are paired, where the "kill" command is run 1 minutes before the "run" command.

Each line of the cron commands have several components we use ([more about cron](https://en.wikipedia.org/wiki/Cron)), in the following format:

`[1, a number] [2, a list] [3] [4, commands as string]`

1. `minute`
2. `hour` in [UTC](https://time.is/compare/UTC) (a comma list in this case to represent several times to run)
3. `other timing` day of the month, month of the year and day of the week (we don't use these so `*` indicates all for that time block)
4. commands separated by `&&`
    1. We move into the correct folder, e.g., `cd bang`
    2. Then we run the current process, e.g., `kill` or `node`. In both these cases, we also send the output to a log file, which is what the `>> c01.log 2>&1` is doing. 

So, for example, `1 13,16,19` will mean that the script will run at 13:01, 16:01, and 19:01 UTC.

Edit the cron to target the correct url (`c01-c09`), port (`3001-3009`), and flags, e.g., `--condition=treatment`. Also be sure not to overlap timing with other ports by ensuring that the timing (part [1] and [2] of the command) are spaced sufficiently far apart (at least 20 minutes) from other commands in the crontab. For the most part, the timing in the existing script on the server should be good.

Running `crontab -e` in the shell provides a vim environment to edit the script, saving the session will update the cron scripts and they will be immediately active.