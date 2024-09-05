# Preface
This page will document some of the important methods in the db-access.js file.

# Querying
The `query()` method allows us to easily query the database without repeating ourselves over and over again.
It utilises a `try .. catch ...` block to attempt a query and catch any potential errors to prevent disruption to the flow of the code.
It also measures the time spent on each query.

# Obtaining Data
Here, I've made some frequently used methods to fetch data from the database. I plan to make a caching system to improve system performance soon.

## getUIDByDiscord
This method returns a `Promise` that resolves with the user's corresponding unique UID, based on their `user_discordID`.
If the user cannot be found, then it will reject with an error message.