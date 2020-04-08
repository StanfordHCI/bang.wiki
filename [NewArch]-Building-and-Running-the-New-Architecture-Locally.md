This is for the code in the [newArch](https://github.com/StanfordHCI/bang/tree/newarch) branch. 

### Getting started
Aside from running `tsc` each time you pull, you should only need to do the things in this section _once,_ for basic setup purposes.

1. Make sure that you have the repository cloned. If you don't, open up terminal and run 
`git clone https://github.com/StanfordHCI/bang.git`
2. Basic branch setup.
- Switch to the `newarch` branch.
- Run `npm install` in the github directory to get all the dependencies. 
- If you don't have typescript, run `npm i typescript`. 
- Run `tsc` which will watch for changes to typescript files and compile them into javascript. **IMPORTANT: You should run `tsc` EVERY TIME you update server code INCLUDING `git pull`.** The purpose of `tsc` is to build generated .js files, which you run when you launch the server. You can run `tsc` standalone, or use the (equivalent) alternatives if the standalone is: 
> `tsc -p tsconfg.json`

> `npx tsc`
- You may find that `tsc`'s output hangs after `Watching for file changes.` This does not affect the system, and you can Ctrl+C to exit if it hangs after this line. 
3. Make sure you're set up to use the [MTurk API](https://docs.aws.amazon.com/AWSMechTurk/latest/AWSMturkAPI/Welcome.html), or otherwise obtain AWS keys. This will be important for getting authentication to launch the task on MTurk.
- [Instructions for setting up AWS keys](https://glitch.com/edit/#!/mturk?path=README.md:1:0)
4. Create a `.env` document by running `echo >> .env` **The `.env` is important because it sets up the parameters and authentication.** 
- Note: Pay special attention to the `ADMIN_TOKEN` token field; this will be relevant later in the setup process. For your local server, `ADMIN_TOKEN` can be any value.
- Content of env file: 

```PowerShell
AWS_ID=YOUR_AWS_MTURK_ID
AWS_KEY=YOUR_AWS_MTURK_KEY
TEAM_SIZE=2
NODE_ENV=development/production [var for setup front build and etc, not for mturk]
API_HOST=http://localhost:3001/ [server host]
MONGO_URI=[see next step]
ADMIN_TOKEN=your admin token
TEST_WILL_BANG_QUAL=will bang qual id from mturk 
TEST_HAS_BANGED_QUAL=has banged qual id from mturk
PROD_WILL_BANG_QUAL=will bang qual id from mturk
PROD_HAS_BANGED_QUAL=has banged qual id from mturk
MTURK_FRAME=ON/OFF [OFF = launch experiment without main HIT, just with site; ON = inside mturk frame, with main HIT.]
HIT_URL=http://localhost:3000/ [front end host]
MTURK_MODE=off/test/prod [DANGEROUS: if 'prod', it uses real mturk account; if no value - sandbox, if 'off' - work without mturk.]
MTURK_NOTIFY_ID=special mturk worker-user for notifications about experiment.
```
Explanation of .env variables:
- `will bang` and `has banged` qual id's are used to communicate with the AWS Mturk API, request those from dev team
- The `HIT_URL` is where the front-end is going to be displaying, usually it is localhost:3000 for local testing. The .env on the actual server has the `HIT_URL` value as the actual link (bang-prod.deliveryweb.ru) so all the MTurkers see.
- Keep `MTURK_FRAME=off` for your .env, this is legacy stuff
- The `MTURK_MODE` is the mode in which the app runs. If it's off, the app is not going to care about MTurk id's. You want it to be off when you create fake users since you don't have actual MTurk id's. You want it to be test when you want to test it using the sandbox mode (See AWS setup above), and finally, you want it to be on for the production when the app will be dealing with real MTurk id's.
- Usually you want `MTURK_MODE=off` for your local development. It's already handled on the production server

5. Set up MongoDB (ver. 4.0)
- To set up the MongoDB, install [MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/) on the terminal.
- Once you're done installing MongoDB, it's time to connect a mongo shell. Run `mongod` to start Mongodb (you may need to override with `sudo mongod` if this doesn't work), then `mongo` on the terminal to open the shell. 
- When you're in the shell, create a [database](https://www.tutorialspoint.com/mongodb/mongodb_create_database.htm)
- Sample code for creating a database:
> `use [name of your database]`

* then, add a [user](https://docs.mongodb.com/manual/reference/method/db.createUser/) to the database. Make sure you set a simple username and pwd because you'll be using it in your .env file.
- Sample code for adding a user:
> `db.createUser({user: "accountUser",pwd: "password",roles: [ "dbAdmin" ]})`
- Open your .env file and change the MONGO_URI to `mongodb://user_name:password@localhost/name_of_db_you_created`
6. Build the front-end interface in production mode by running `npm run build-front.` This will create the built folder.
7. Create at least one fake user for browser authentication purposes.
- The authentication process checks for a bang-token in local storage that matches a user. Thus, your database needs at
least one user with a token id.
- In order to test an experiment locally, you will also need to create "fake users" so that you can mimic the chatroom and test the interface.
-Use a script to assist with both.

    1. Open `server/index.ts`.
    2. Find the block of code, currently commented out, that begins with ``if (process.env.MTURK_MODE === 'off)``
    3. Uncomment out the code.
    4. Run tsc again, restart the server (`node built/index.js`), and restart production (`npm run start-front`). This creates 16 "fake users" in the mongo database.
    5. Go back to `server/index.ts` and comment the code out again.
    6. Run tsc again, and restart the server to prevent continuously creating "fake users" that already exist.

### Running locally
You need to do the steps in this section _each time you run a local experiment_. You will need to have at least 2 terminal windows open per experiment, as you need to be able to run **both a front-end server and a back-end server at the same time.** 

1. Start the backend server (port 3001), by running `node built/index.js`
2. To start production, run `npm run start-front` (port 3000).
- When you do this, a browser window should automatically open.
- You should expect this browser window to say `wrong credentials`, this is because you have not yet added any authorization credentials. This automatically-opened browser is going to be the 'admin control panel' for future experiments, where you can set up and monitor experiments as they run. That's why you need to add the admin authorization for this window.
3. To give this window admin authorization, you'll need to add keys to the local storage of the page.
- To add the keys, type the following in the Browser Dev Console (In Chrome, you can get to this via: View -> Developer -> Inspect Elements):
> localStorage.setItem("bang-token", "value");
- If you used the default code to auto-create 16 dummy users, a bang value between 2001 and 2016 will work.
> localStorage.setItem("bang-admin-token", "value");
- Your bang-admin-token should match the value of ADMIN_TOKEN in your .env! Otherwise, you will receive an error.
- Refresh the page to reflect the updates
- Chrome should auto-remember the keys, but if you ever get "Not logged" then you'll need to add them again

### Running local experiments
NOTE: This section assumes that you have already completed the "Getting Started" and "Setting up both servers to run locally" sections.

1. Now that you're set up, create a [template](http://localhost:3000/templates). This template reflects the kind of experiment that you want to run.
2. Once you've created a template, create a [batch](http://localhost:3000/batches) with your template. You can choose masked (users will work together again without knowing it) or unmasked (users will be told that they are working with the same team as a previous round).
3. Now that there is a batch, you need to add users. When you open a tab as a user, the [waiting room](http://localhost:3000/waiting) will say that it is waiting on `n` users, depending on the TEAM_SIZE.
- There are two ways to add users. **If you followed the optional instructions to automatically create 16 users**: 
* Go to the [users](http://localhost:3000/users) tab. Here, you should expect to see a list of 16 users, in a table that presents 16 unique URL's.
* Open a private/incognito window with each of the URL's displayed in the table. Each time you open a tab, the number of users the waiting room is waiting on should decrease by 1.
- **If you did not follow the optional instructions**: 
* Open up a private or incognito window with the url: `http://localhost:3000/workerId=XXXX&assignmentId=test`. Replace 'XXXX' with tokens ranging from 2001 to 2016. You can check if it is a different user by opening the local storage's bang-token, which should represent the XXXX digit you chose. 
- **if you see a blank screen, it's very likely that you did not open a private/incognito browser. If you open the url on a browser that has the authentication token, you will be in "admin" mode and will not be able to see the task.**
- Check the waiting room to make sure Bang is recognizing each open window as a different user. 
4. Once all the users have joined the waiting room, it will prompt each user to begin the task. 

## What's the token for?
* The tokens are used to identify which user is currently accessing the platform and determines what the user can have access to. 
* `bang-admin-token` allows you administrative access, which means you can create templates, add batches, and view the fake users.
* `bang-token` connects you to a user that will be re-directed to the waiting room. Once there are enough users, they will join a batch and do the experiment.

## Tips
* If you don't have a built folder or a built/index.js pathway, it is because you haven't run `tsc` or don't have typescript installed. Install typescript by running `npm i typescript`.
* If you're seeing _Wrong Credentials_, you may want to check your local storage and see if the keys are correct. Also make sure your bang-token matches the token of a user in the mongo db. 
* If you're getting a MongoConnection error when you run `node built/index.js`, you're not connected to MongoDB. You may have to check your MONGO_URI and the user you created in the database. 
* Make sure your ADMIN-TOKEN in the .env folder is **identical** to the bang-admin-token.
* If you have "fake users," you should open them on an incognito window.

***

### Reflections on getting things to work
* Ask lots of questions! It was really difficult for me to understand what a template or a batch was, or even why we needed bang-token or bang-admin-token.
* Take note of buggy things that bother you. (For ex, the survey after each task is auto-timed and may go into the next task without letting you finish)
* Have to run three different windows, Mongo, Backend (node), and the front end (npm run)