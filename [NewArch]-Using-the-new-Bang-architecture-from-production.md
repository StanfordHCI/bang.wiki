This is for the code in the [newArch](https://github.com/StanfordHCI/bang/tree/newarch) branch. 

# Setup required
1. **Authentication keys**
* When running Bang from production, you will need to set authentication keys for your browser before you are able to access the online interface. Adding the `bang-admin-token` to your browser is the same as when you set up your local access keys.  
- Type the following in the Browser Dev Console (In Chrome, you can get to this via: View -> Developer -> Inspect Elements):
> localStorage.setItem("bang-token", "value");
> localStorage.setItem("bang-admin-token", "value");
* You need to ask Mark or Arkadiy for the appropriate admin key values.

2. **Important endpoints**
* All of the endpoints are based on the production [website](https://bang-prod.deliveryweb.ru). From here, you will be able to run your experiments! The following endpoints are important, and will allow you to...
* _Make a survey for the template_: [/surveys](https://bang-prod.deliveryweb.ru/surveys)

Note that surveys created in prod will be stored on the server and not accessible via the local or dev endpoints unless you transfer manually or via JSON upload (recommended). Vice Versa applies if you develop surveys on local or dev endpoints.
* _Make a template for an experiment_: [/templates](https://bang-prod.deliveryweb.ru/templates)
* _Start/view a batch for your experiment_: [/batches](https://bang-prod.deliveryweb.ru/batches)
* _View the users in your experiment_: [/users](https://bang-prod.deliveryweb.ru/users)

# Switching from Sandbox to Production

## Way 1: Using bang-dev.deliveryweb.ru (Recommended)
Instead of using `bang-prod`, launch the task on [bang-dev.deliveryweb.ru](bang-dev.deliveryweb.ru). Here, do the same steps as you would on `bang-prod`. You may need to ask for a new admin key. Testing batches using the dev endpoint is recommended prior to running live on prod.

## Way 2: Switch bang-prod from live to sandbox
If you want to switch from launching in the sandbox to launching live on MTurk, this should be done via the remote server, as follows:
1. Log into the server using `ssh`. Ask Mark for credentials.
2. Navigate to /var/www/bang-prod.deliveryweb.ru.
3. Open the file called `env`.
4. Change the setting `MTURK_MODE` to *test* if you want to launch to sandbox, and to *prod* if you want to launch live in MTurk.
5. Once done editing, run the following commands to save the new env:
> `su bang-prod`
> `pm2 restart index`

# To View Logs as A Batch Runs
After logging into the bang server (`ssh`ing into the remote):
>`su bang-prod`
>`pm2 logs`

# What to Expect When You're Expecting (a Launched Task)
1. After a batch is launched, **you may have to wait for a little while before you see the HIT on MTurk.** This is because the HIT is created every 4 minutes, the 00, 04, 08, and so on. (For example: 7:00 PM, 7:04PM, etc.)
2. **You are only allowed to have one live batch at a time.** Thus, you must either wait for the first batch to finish (or cancel it) before running another, or you will get an error.