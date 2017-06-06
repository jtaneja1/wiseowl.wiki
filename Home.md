Welcome to the wiseowl wiki!

## Vision Statement:
Develop a BookLog application which can be used by anybody to record and log details about books read by them, including personal notes and review comments.

## Project Overview:
The WiseOwl BookLog application will be a web based application, hosted on the Amazon cloud servers and accessible via the internet. It can be used by anybody to create an account to start tracking his/her book reading history. Logged in users can create personal notes about the books they read, including personal review comments and other details like whether the book was bought or borrowed from a library or rented. The user will also be able to view the list of all the books they have read and reviewed. Each user will have their own personal space on the website and will not be able to view data belonging to other users.

## Technical Overview:
The application logic will be written in Java using SpringMVC framework, which will integrate with the backend database server using an ORM framework like Hibernate. The database used will be an open source RDBMS like MySQL. The application logic will be exposed via RESTful webservices, which can then be used by any front end view technology like a mobile app or an HTML based web application. Since the scope of this project is limited, for the current version of the application the front end will be developed in HTML and CSS.The application will make use of build tools like Maven and Spring Boot, and will be deployed on Amazon(AWS) EC2 servers.

## Elevator Pitch:
"We often don't think of books when it comes to information technology but they remain a vital tool for learning and pleasure. Almost every university requires the use of books for learning purposes, and virtually every topic is enriched by writing on the subject.

The WiseOwl application seeks to enhance the experience and integrate one of the oldest pieces of information technology with some of the newest. Efficient note taking can be performed using the application and allow students and researchers to efficiently document notes and self review works for later review. The information can be accessed from a variety of platforms from the cloud.

How often have you learned something reading and then had to constantly refer back to the material? This application will allow you to quickly refer to your notes and get back to the meat of the book you read. How much time have you spent looking back at material you've already reviewed? How many times have you lamented lost notes from prior readings?"

## Project implementation methodology:
Lean and Agile software development methodology will be used to implement the project. The application will be implemented in three Iterations, with each iteration delivering a subset of the overall application. Each subset will consist of specific user stories 

## Project tools:
The following tools will be used by the development team to develop the application:
* Git version control
* Eclipse IDE (Neon) can be downloaded here: https://eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/neon3
* MySQL workbench

## Technical Design/Architecture:
[Architecture Document](https://docs.google.com/document/d/1zcIZoNrrTcT9PWFUrly02RyD33eYkknyL0DzAU-S0zw/pub)

## Git team best practices:


## Backlog User stories:
The following User stories will be needed to have a minimum viable product and will be delivered in three iterations:
  
1. User Login: As a user, I should be able to login using my credentials. I should be able to use all the features of the application after logging in.
2. User Registration: As a user, I should be able to register and sign up with the web application. After signing up, I should be able to use the credentials and login.
3. Adding a Book/review: As a user, I should be able to add a book review for any book which I have read, and add details like title, author, review comments and rating for the book.
4. Updating a Book review: As a user, I should be able to update a book review for the books that I have read and reviewed. Details like title, author, review comments and ratings can be updated.
5. Viewing all reviewed books: As a user, I should be able to view all my books which I have reviewed till date. I should also be able to sort the books by rating/date read/title/author
6. Adding a book to read later: As a user, I should be able to add a book to the list of books to be read later, and add details like title and author.
7. Viewing all books to be read later: I should be able to view all the books which are in my For later list. I should be able to sort all the books by date added/title/author
8. Change profile/password: As a user, I should be able to change my profile details like name, address, email and password.

#### Iteration 1 Goals:
In addition to setting up the database with test data, and setting up the development/deployment environments, User story 'User Login' will be completed at the end of Iteration 1, including complete database integration. 

#### Iteration 2 Goals:
The following user stories will be completed at the end of Iteration 2:
* Adding a Book/review
* Updating a book review
* Viewing all reviewed books

#### Iteration 3 Goals:
The following user stories will be completed at the end of Iteration 3:
* User Registration
* Updating profile/password
* Adding a book to read later
* Viewing all books to be read later
