**Method Name**: Get completed books

**URI**: /book/getcompbooks

**Description**: This method is used to get all books reviewed for the logged in user,from the database

**HTTP Method**: GET

**Input Body**: The input body will be empty

**Output**: The method call will return HTTP response code of 200 for success and 500 for Internal server error in case of 
failure. In case the session is not active and the user has timed out, a null will be returned by the server, following 
which the user will be redirected to the login page by the angularjs controller.
If the response code is 200, the body of the response will contain the JSON object with an array of Book objects.

**Sample output**:
[{book_title: "Title1",   
book_author_name: "Author1",   
book_read_rating: "4"...},  
{book_title: "Title2",   
book_author_name: "Author2",   
book_read_rating: "5"...}]  
...  