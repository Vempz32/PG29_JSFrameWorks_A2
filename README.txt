all you need to do to run the app once it is downloaded is just run "npm run dev" in the command prompt for both the backend and frontend servers to get both servers running.
I added a leaderboard page aswell as two buttons one that allows you to sort the leaderboard by highest or lowest score and a button that "Arcadify" like arcade highscore names by shortening the players names to the first 3 letters
I also created a contact page that allows you to submit a form that includes submitting your phone number, first and last name as well as email and finally your message all fields are mandatory except for email as other ways of contact were provided so its not a required field

New changes:
Setup: Get the MySQL database attached in the project and run it in MySQL Workbnech
Create a backend/.env and add all the import all of the environment variables 

MYSQL_HOST=localhost
MYSQL_USER = root
MYSQL_PASSWORD=Vempz3212.!
MYSQL_DATABASE = LeaderboardData

MONGODB_URI=mongodb+srv://admin:spencer@spencer.fgnewwd.mongodb.net/?appName=Spencer
run the backend and frontend both with npm run dev

I had issued with the mongoDb for some reason it would never accept the password for the database i had tried to reset the password multiple times to no luck as well i tried to make a new user all with admin permissions but none worked all the code is in there for it to work just commented out it just wasn't able to go through to the sever