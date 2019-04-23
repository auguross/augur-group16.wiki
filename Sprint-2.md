# Group 16 Sprint 2 Wiki Page
# Austin Hales & Yizhen

## General Design
1. Clarify Functional Requirement Specs for Use Cases:

After talking with Dr. Goggins, it was decided that inserting new information and editing information in the database by using a web form would not be feasible with the time that we have allotted. I will talk to him about how to change / replace these use cases in the future.



2. Changes to ERD
3. Design Documents
* Data sources, functions, full inventory
Database, Web server, Flask application
* How different software components communicate
4. Full visual design for the all the ways users interact with your system

## Coding

1. SQL DDL
2. Implement DB Schema
3. Added Code for first Prototype

augur/augur/datasources/ghtorrent/ghtorrent.py
* Added function that will query information about the selected project from the database

augur/augur/datasources/ghtorrent/routes.py
* Add our project information to the list of metrics

augur/frontend/app/components/NewForm.vue
* Added function, that when fully functioning will be used to display the results of the query onto the webpage

augur/frontend/app/AugurAPI.js
* Added Project Information to the list of Endpoints

4. Unit Tests

## Testing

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