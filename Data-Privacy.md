We are not storing any user location data with our website, but we are sending it via an API request to a third party in order to calculate the nearest bus stops. This information is input by the user. We do not have control over what happens to the data once it is sent off to the TomTom API server, and if there is a data breach in TomTom, we can not be sure that our data will remain private. However, information such as usernames and emails is not included in this request, so it is still unattributable to any specific user.
We are storing a search/ride history of users in the database who opt-in to store this information. Users can always delete their history which will automatically erase the data stored. The ride history will include the user’s location, closest bus stop, and information about the buses that are expected to arrive at the stop in a short time.

Our website only stores the account login information for each user on a central database. This information includes:
* Username
* Email
* Password

No two standard users will have access to each other's information. Only administrative users (us) will have access to the data.
Passwords are salted and stored using PBKDF2 encryption.