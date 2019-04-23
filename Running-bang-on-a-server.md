1. Log into the server. Currently we are using `ubuntu@c01.dmorina.com`. You can use `ssh`: 
  ```PowerShell
  ssh -i ~/.ssh/sh-batch.pem ubuntu@c01.dmorina.com
  ```
or `mosh`: 
  ```PowerShell
  mosh --ssh="ssh -i ~/.ssh/sh-batch.pem" ubuntu@c01.dmorina.com
  ```
2. `cd` into the folder in which you are working.
3. Double check that the switches in the top of `server.js` and `public/client.js` are correct. Specifically:
    - Check that the surveys you want are `true` or `runningLive`
    - waitChatOn is `true` in both `server.js` and `client.js`
4. Adjust `.env` to reflect the group size and task duration you want.
    - Right now running larger than 4 and longer than 10 minutes per task are not reliable
    - Testing with `RUNNING_LIVE=FALSE` uses the sandbox and is necessary if you are testing new functionality on the codebase.
    - Once ready, switch `RUNNING_LIVE=TRUE` and `RUNNING_LOCAL=FALSE` to be able to launch live HITs.
5. Check to see if anyone else is running. Start by running `ps -ax | grep -i node`. This will tell you if there are any other node processes running. Its fine to run at the same time as others on other ports, BUT, we don't like to start new HITs while another one is still in waitChat. So if you do see another task running, try to check in to see if its finished waitChat or not.
6. Run with:
```PowerShell
nohup node server.js >> bangLog.log 2>&1 &
```
This command lets you run the server without staying connected and watching it closely. You can store the log elsewhere by changing that part of the command. Alternatively you may use a [[cron script|Cron-scripting-Bang]] to schedule future runs of bang.

7. Watch the log as it runs with `tail -f status.log`
8. If you need to cancel the hit:
    - visit the `[HIT url]/god.html` page and press the `cancel` button to bonus workers and stop their sessions.
    - terminate the node process via: `kill [PID]`. You can find the PID by running `ps -ax | grep -i node`