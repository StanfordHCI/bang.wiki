1. Clone the repository then run `npm install` in the directory to get all the dependencies. Make sure you're set up to use the MTurk API. I have [an intro](https://glitch.com/edit/#!/mturk) that can get you started. 
2. Add an .env with the following content (and your keys instead of the placeholders):
```PowerShell
AWS_ID=YOUR_AWS_MTURK_ID
AWS_KEY=YOUR_AWS_MTURK_KEY
RUNNING_LIVE=FALSE
RUNNING_LOCAL=TRUE
TEAM_SIZE=4
ROUND_MINUTES=10
```
3. Start the server by running `node built/server.js`. 
4. See it in action at: http://127.0.0.1:3000/?test

### Unpacking the settings
1. `RUNNING_LIVE` is a Boolean. `TRUE` means you will use your actual MTURK money and workers will actually be able take assignments of your HIT. Only set it to `TRUE` when you have double checked that everything works with it `FALSE`. `FALSE` uses the sandbox which means you won't spend money, and you won't anger workers if things aren't working.
2. `RUNNING_LOCAL` is a Boolean that switches some URL related settings. It should be `TRUE` when testing on a personal computer and `FALSE` when running for production on a server.
3. `TEAM_SIZE` is the integer number of people on each team. Bang will recruit `TEAM_SIZE`<sup>2</sup> participants to be part of the experiment. In practice it is capped at 4 but in theory we can run larger teams. 
4. `ROUND_MINUTES` is a float number of minutes for which each chat segment of the experiment runs. For testing we often use `0.1`, or `1`. For production we usually use `10`. 