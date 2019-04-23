# Group 16 Sprint 2 Wiki Page
# Austin Hales & Yizhen

## Deployment Environment
[Deployment Environment](http://ec2-18-217-141-58.us-east-2.compute.amazonaws.com:3333/)

## General Design
1. Clarify Functional Requirement Specs for Use Cases:

After talking with Dr. Goggins, it was decided that inserting new information and editing information in the database by using a web form would not be feasible with the time that we have allotted. I will talk to him about how to change / replace these use cases in the future.

2. Changes to ERD

### ERD
[[https://github.com/austin-hales/AugurSemesterProject/blob/master/Images/ERD.png|alt=ERD Image]]

No changes were made to the ERD.

3. Design Documents
* Data sources: Ghtorrent database
* Functions: 
1. project_information(self, owner, repo=None) 
* Searches / returns the row in the projects table that matches the project that was selected / searched for

* Full Inventory
Web Server: AWS EC2 that will be the deployment environment
Flask Application: Used to build the webpages
Ghtorrent Database: used to stored information that is displayed on web page

* How different software components communicate

[[https://github.com/austin-hales/AugurSemesterProject/blob/master/Images/Diagram.png|alt=Component Communication]]

Credit: Yizhen

4. Full visual design for the all the ways users interact with your system
[[https://github.com/austin-hales/AugurSemesterProject/blob/master/Home.png|alt=Home Page]]
[[https://github.com/austin-hales/AugurSemesterProject/blob/master/NavBar.png|alt=Nav Bar]]
[[https://github.com/austin-hales/AugurSemesterProject/blob/master/DisplayInfo.png|alt=Display Information]]

The user will search a GitHub URL or select from the list on the homepage. Then by clicking on the Info tab on the right side of the nav bar, the user will then see the information linked with the previously selected project on the webpage.

## Coding

1. SQL DDL
 For our use cases, we are using pre-existing tables from the ghtorrent database.  
 Linked is DDL for the tables that we are using
[DDL creation](https://github.com/computationalmystic/augur-group16/blob/master/sql.md)

2. Implement DB Schema including dummy data
* Project table that we are using already has a good amount of data so no dummy data was needed 
3. Added Code for first Prototype

augur/augur/datasources/ghtorrent/ghtorrent.py
* Added function that will query information about the selected project from the database

augur/augur/datasources/ghtorrent/routes.py
* Add our project information to the list of metrics

augur/frontend/app/components/NewForm.vue
* Added function, that when fully functioning will be used to display the results of the query onto the webpage

augur/frontend/app/AugurAPI.js
* Added Project Information to the list of Endpoints

4. Unit Tests that should be created
* Selecting different projects and confirming that the information linked with that project is displayed on the web page

## Testing
* Not able to perform testing at this stage

## Technical / Nontechnical Issues
### Technical Issues

1. Use Cases & Scope

* What I did: Much of the week, I spent on trying to figure out how to grab information from an HTML form, load the data into an SQL Query so that it could be inserted in the database. After talking with Dr. Goggins, Carter Landis, and Gabe Heim on Saturday, they all agreed that this would be very tough to do within the amount of time we have left.

* How I addressed those problems: For now, I will simply insert / edit information in the database using an application like MySQLWorkbench. I will talk to Dr. Goggins about what I should do about these use cases moving forward.

* Where you are stuck and what kind of help: Since beginning on the viewing / displaying project Information late Saturday, I've made good progress, but I'm having trouble with calling the function that will execute the SQL command and how to get the data to display in the Vue file.

* When you came to office hours to get help: I went to office hours Thursday, Friday, Saturday, and Monday morning

### Nontechnical Issues
1. Team Contributions

Spoke to Dr. Goggins about this issue, and I can be more in depth in a team evaluation

Credit:
* Wiki Page: Austin
* Design Document: Yizhen
* Code: Austin