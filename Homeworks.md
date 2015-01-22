I will be keeping track of Homework assignments (big and small) for the seminar on this page. Homework assignments will typically be small programming assignments or tasks that need to be completed by all members of the class. I will make it clear for each assignment how it should be submitted.

## Homework for Week 1

### GitHub User Name

Send Prof. Anderson your GitHub user name, so he can add you to the [Data Engineering GitHub Organization](https://github.com/cu-data-engineering-s15) that will, in turn, allow you to edit this wiki and provide access to the repos that we create for the class throughout the semester.

### Simple RESTful service

Write a simple RESTful service like the one that Prof. Anderson presented in lecture on Thursday. You can use the source code from the [Contacts repo](https://github.com/cu-data-engineering-s15/contacts) as inspiration or you can write a service in a programming language / framework that you know better.

Your service should have one model object (what REST calls a *resource*) and respond to GET (display all objects and display one object), POST (create new object), PUT (update an existing object), and DELETE (delete an existing object) requests for that resource. Your simple service should have a set of tests that test each of the endpoints that it supports and a client library that can be used to access the service. Finally, your simple service should make use of a database of some sort to store its data. Your service should be able to be launched in "test mode" or "production mode" and use the appropriate database.

You are encouraged to work in teams on this assignment. You will submit this assignment by creating a public repo on GitHub (commit early! commit often!) and adding Prof. Anderson as a collaborator on it (as well as your team members). Your service is due by 11:59 PM on Friday, January 30th.