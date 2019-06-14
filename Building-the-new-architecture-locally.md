### Getting started

1. Make sure that you have the repository cloned. If you don't, open up terminal and run 
`git clone https://github.com/StanfordHCI/bang.git`
2. Switch to the `newarch branch` and then run `npm install` in the github directory to get all the dependencies. If you don't have typescript, run `npm i typescript` and then run `tsc` 
- **Running `tsc` is very important. You should do this EVERY TIME YOU `git pull`.** The purpose of `tsc` is to build generated .js files. These files need to be kept up to date with the code in the branch.
- You can run `tsc` standalone, or use the (equivalent) alternative: 
> `tsc -p tsconfg.json`
- You may find that `tsc`'s output hangs after `Watching for file changes.` This does not affect the system, and you can Ctrl+C to exit if it hangs after this line. 
3. Make sure you're set up to use the [MTurk API](https://docs.aws.amazon.com/AWSMechTurk/latest/AWSMturkAPI/Welcome.html), or otherwise obtain AWS keys. This will be important for getting authentication to launch the task on MTurk. 
4. Create a `.env` document by running `echo >> .env` **The `.env` is important because it sets up the parameters and authentication.** Pay special attention to the `ADMIN_TOKEN` token field; this will be relevant later in the setup process.
5. Open the `.env` document and input the following content: 

```PowerShell
AWS_ID=YOUR_AWS_MTURK_ID
AWS_KEY=YOUR_AWS_MTURK_KEY
TEAM_SIZE=2
NODE_ENV=development/production //var for setup front build and etc, not for mturk
API_HOST=your host
MONGO_URI=your mongo connect uri
ADMIN_TOKEN=your admin token
TEST_WILL_BANG_QUAL=will bang qual id from mturk
TEST_HAS_BANGED_QUAL=has banged qual id from mturk
PROD_WILL_BANG_QUAL=will bang qual id from mturk
PROD_HAS_BANGED_QUAL=has banged qual id from mturk
MTURK_FRAME=ON/OFF //OFF - launch experiment without main HIT, just with site; if ON - inside mturk frame, with main HIT.
HIT_URL=http://localhost:3000/ or https://bang-dev.deliveryweb.ru/, url for mturk mail when FRAME=OFF
MTURK_MODE=off/test/prod ; DANGEROUS: if 'prod', it uses real mturk account; if no - sandbox, if 'off' - work without mturk.
MTURK_NOTIFY_ID - special mturk worker-user for notifications about experiment.
```

6. Set up MongoDB (ver. 4.0)
- To set up the MongoDB, install [MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/) on the terminal.
- Once you're done installing MongoDB, it's time to connect a mongo shell. Open a new tab and run `mongo` on the terminal. 
- When you're in the shell, create a [database](https://www.tutorialspoint.com/mongodb/mongodb_create_database.htm)
- Sample code for adding a user:
> `use [name of your database]`
– then, add a [user](https://docs.mongodb.com/manual/reference/method/db.createUser/) to the database. Make sure you set a simple username and pwd because you'll be using it in your .env file.
- Sample code for adding a user:
> `db.createUser({user: "accountUser",pwd: "password",roles: [ "dbAdmin" ]})`
7. Open your .env file and change the MONGO_URI to `mongodb://user_name:password@localhost/name_of_db_you_created`
8. Build the front-end interface in production mode by running `npm run build-front.` This will create the built folder.
9. Then, connect the backend server (port 3001), by running `node built/index.js`
10. To start the server, run `npm run start-front` (port 3000)
11. Once you've run the server, you'll need to add keys to the local storage of the page. Right click to inspect the page > Application > Local Storage and add the keys given to you by Mark.
- Note that to add the keys, you can also use the following in the Console (after inspecting the page):
> localStorage.SetItem("key", "value");

### Running local experiments
1. Now that you're set up, create a [template](http://localhost:3000/templates).
2. Once you've created a template, view the saved template in the [batches](http://localhost:3000/templates). 
3. The [waiting room](http://localhost:3000/waiting) will say that it is waiting on `n` users, depending on the TEAM_SIZE.
* To fake users, open up a private or incognito window with the url: http://localhost:3000/workerId=XXXX&assignmentId=test. Replace 'XXXX' with tokens ranging from 2001 to 2016. You can check if it is a different user by opening the local storage's bang-token, which should represent the XXXX digit you chose. 
* Check the waiting room to make sure Bang is recognizing each open window as a different user. 
4. Once all the users have joined the waiting room, it will prompt each user to begin the task. 

## Tips
* If you don't have a built folder or a built/index.js pathway, it is because you haven't run `tsc` or don't have typescript installed. Install typescript by running `npm i typescript`
* If you're seeing _Wrong Credentials_, you may want to check your local storage and see if the keys are correct. 
* If you're getting a MongoConnection error when you run `node built/index.js`, you're not connected to MongoDB. You may have to check your MONGO_URI and the user you created in the database. 
* Make sure your ADMIN-TOKEN in the .env folder is **identical** to the bang-admin-token.

***

### Reflections on getting things to work
* Ask lots of questions! It was really difficult for me to understand what a template or a batch was, or even why we needed bang-token or bang-admin-token.
* Take note of buggy things that bother you. (For ex, the survey after each task is auto-timed and may go into the next task without letting you finish)
* Have to run three different windows, Mongo, Backend (node), and the front end (npm run)