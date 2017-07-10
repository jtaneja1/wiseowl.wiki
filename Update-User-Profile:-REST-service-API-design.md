Method Name: Update User Profile  

URI: /user/updateprofile  

Description: This method is used to update the user profile details, including firstname,lastname,nickname and date of birth  

HTTP Method: POST  

Input Body: The input body will be the User JSON object  

Output: The method call will return HTTP response code of 200 for success and 500 for Internal server error in case of failure. In case the session is not active and the user has timed out, a null will be returned by the server, following which the user will be redirected to the login page by the angularjs controller.  

Sample input: {firstname: "Firstname", lastname: "Lastname", nickname: "nickname", dob:"2017-06-15" ...}  