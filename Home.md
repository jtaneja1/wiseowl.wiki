Welcome to the wiseOwl wiki!

## Vision Statement:
Develop a BookLog application which can be used by anybody to record and log details about books read by them, including personal notes and review comments, which are viewable only by the user creating them for their personal reference.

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

## Initial Development Environment Setup

0. Install Eclipse Neon if you have not already done so.

1. Install JDK 1.8. and set/create the JAVA_HOME environment variable. To set JAVA_HOME in a Windows environment go to Control Panel, select System, go to Advanced System Settings and then click the Environment Variables button.

2. Install Maven v3.1.1 (https://archive.apache.org/dist/maven/binaries/) and set M2_HOME. To set the M2_HOME Windows environment go to Control Panel, select System, go to Advanced System Settings and then 
click the Environment Variables button.

3. Clone the repo located at https://github.com/jtaneja1/wiseowl.git

4. Open the project in Eclipse Neon.

5. Build the project:
  Right Click the wiseowl project and select Run As > 'Maven Install'. Maven builds the project and creates a jar file 
  wiseowl-0.0.1.jar in the 'target' folder.

6. Restart Eclipse.

7. Run the application: Right Click the wiseowl project and select > Run As > 'Java Application' and select the Main class 'Application - com.edu.westga.cs6920'. You will see errors related to the MySQL server, as we still have not setup the MySQL database, ignore them for now. The embedded tomcat server will start up, and the last line in the console logs will be "Started Application in xxxx seconds"

8. Access the test page in your browser, to verify tomcat startup: http://localhost:8080/webapp/html/helloworld.html. 

You should see the message "Spring boot Setup successful!" this will verify the process was successful.

## Git team best practices:
The VCS being used for the WiseOwl application is the Git VCS. This section lists the best practices which will be followed by the development team to ensure that there are no code conflicts in the master branch and that all check-ins result in a deployable build.

#### Introduction:
Git is a distributed VCS, where every developer has their own copy of the entire project. There is one public repo hosted on GitHub and a private repo setup locally on the developer's machine. Each developer has an entirely isolated development environment and merge code from their private repo to the public repo at their own convenience. 

#### Best practices:
1. Commit often, but do not commit half-done work:
Committing often keeps commits small and reduces the likelihood of merge conflicts. Having few large commits and sharing them rarely, in contrast, makes solving conflicts more difficult. Also, never commit a half-done feature which leaves the application in an unstable state and not deployable. 

1. Test before you commit:
Before committing a feature, test it thoroughly to make sure it really is completed and has no side effects. 

1. Write good commit messages:
Explain in about 40-50 words what functionality change the commit addresses. 

1. Pull before you push:
This is the most important point about Git workflow in a team environment. Before you start working on a new feature, make sure that you pull in the latest code from the master repo. Once you are done building, testing, and committing a feature locally in your private repo, pull in the changes from the master repo into your private repo. This will bring in all changes committed and pushed by other developers to the master repo since you last synced. If there are any conflicts at this point, resolve them locally. Once all conflicts have been resolved, push your changes from your private repo to the master repo for others to consume. 

## Backlog User stories:
The following user stories will be needed to have a minimum viable product and will be delivered in three iterations:
  
1. User Login: As a user, I should be able to login using my credentials. I should be able to use all the features of the application after logging in.
1. User Registration: As a user, I should be able to register and sign up with the web application. After signing up, I should be able to use the credentials and login.
1. Adding a Book/review: As a user, I should be able to add a book review for any book which I have read, and add details like title, author, review comments and rating for the book.
1. Updating a Book review: As a user, I should be able to update a book review for the books that I have read and reviewed. Details like title, author, review comments and ratings can be updated.
1. Viewing all reviewed books: As a user, I should be able to view all my books which I have reviewed till date. I should also be able to sort the books by rating/date read/title/author
1. Adding a book to read later: As a user, I should be able to add a book to the list of books to be read later, and add details like title and author.
1. Viewing all books to be read later: I should be able to view all the books which are in my For later list. I should be able to sort all the books by date added/title/author
1. Change profile/password: As a user, I should be able to change my profile details like name, address, email and password.

## Application URL & test username/password:
http://wiseowl.us-east-1.elasticbeanstalk.com/webapp/html/login.html  
dyoder/password123

## Known issues:
1. Browser cache issue when the cached html and js files are used instead of latest from the server.


## Iteration goals:
#### Iteration 1 goals completed:
In addition to setting up the database with test data, and setting up the development/deployment environments, User story 'User Login' will be completed at the end of Iteration 1, including complete database integration. 

#### Iteration 2 goals completed:
The following user stories were completed in Iteration 2:
* Adding a Book/review
* Viewing all reviewed books

#### Iteration 3 goals targeted:
The following user stories will be completed at the end of Iteration 3:
* User Registration/Profile
* Updating password
* Updating a book review  
* Ensuring that the site is responsive so that the UI adapts to the device screen size and renders well.

#### Tentative goals:
* Adding a book to read later
* Viewing all books to be read later
