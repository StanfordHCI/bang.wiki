### Getting started

1. Make sure that you have the repository clone. If you don't, open up terminal and run 
`git clone https://github.com/StanfordHCI/bang.git`
2. Switch to the newarch branch and then run `npm install` in the github directory to get all the dependencies. 
3. Make sure you're set up to use the MTurk API. 
4. Create a `.env` folder by running `echo >> .env`
5. Open the .env folder and input the following content: 
6. Set up MongoDB (ver. 4.0)
- To set up the MongoDB, install [MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/) on the terminal.
- Once you're done installing MongoDB, it's time to connect a mongo shell. Open a new tab and run `mongo` on the terminal. 
- When you're in the shell, create a [database](https://www.tutorialspoint.com/mongodb/mongodb_create_database.htm)
– Then, add a [user](https://docs.mongodb.com/manual/reference/method/db.createUser/) to the database. Make sure you set a simple username and pwd because you'll be using it in your .env file.
7. Open your .env file and change the MONGO_URI to `mongodb://**user_name:password**@localhost/**name_of_db_you_created**`