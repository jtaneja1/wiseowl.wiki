**Method Name**: Add completed Book  

**URI**: /book/addCompBook  

**Description:** This method is used to add a book review to the database  

**HTTP Method**: POST  

**Input Body**: The input body will be the Book JSON object  

**Output:** The method call will return HTTP response code of 200 for success and 500 for Internal server error in case of failure. In case the session is not active and th user has timed out, a null will be returned by the server, following which the user will be redirected to the login page by the angularjs controller.

**Sample input:**  
{book_title: "Title1",   
book_author_name: "Author1",   
book_read_rating: "1",  
book_ISBN_13:"1234567891234",  
book_read_date:"2017-06-15",  
book_read_format:"2",  
book_read_source:"1"...}  