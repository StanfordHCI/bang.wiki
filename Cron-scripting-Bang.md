On our production servers, launching Bang with a conscript for a particular port looks something like this: 
```PowerShell
0 13,16,19 * * * cd bang && kill $(ps aux | grep '[h]ttps://c01.dmorina.com/' | awk '{print $2}') >> c01.log 2>&1
30 14,17,20 * * * cd bang && kill $(ps aux | grep '[h]ttps://c01.dmorina.com/' | awk '{print $2}') >> c01.log 2>&1
1 13,16,19 * * * cd bang && /usr/bin/node server.js --port=3001 --url=https://c01.dmorina.com/ --condition=treatment >> c01.log 2>&1
31 14,17,20 * * * cd bang && /usr/bin/node server.js --port=3001 --url=https://c01.dmorina.com/ --condition=treatment >> c01.log 2>&1
```
The first two lines kill a previous run, to make sure that the next one doesn't clash on the port.
The second two lines launch bang at the target port. 

Edit these lines to match the target url (`c01-c09`), port (`3001-3009`), and flags, e.g., `--condition=treatment`. Also be sure not to overlap timing with other ports. For the most part, the timing in the existing script on the server should be good.

Running `crontab -e` in the shell provides a vim environment to edit the script, saving the session will update the cron scripts and they will be immediately active.