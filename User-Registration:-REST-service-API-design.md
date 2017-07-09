Method Name: Register User

URI: /user/registerUser

Description: This method is used to register a new user and persist the user profile details, including username and password to the database

HTTP Method: POST

Input Body: The input body will be the User JSON object

Output: The method call will return HTTP response code of 200 for success and 500 for Internal server error in case of failure. No session check is needed for this method as the user has not logged in.

Sample input:
{firstname: "Firstname",
lastname: "Lastname",
nickname: "nickname",
dob:"2017-06-15"
...}