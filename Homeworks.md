I will be keeping track of Homework assignments (big and small) for the seminar on this page. Homework assignments will typically be small programming assignments or tasks that need to be completed by all members of the class. I will make it clear for each assignment how it should be submitted.

## Homework 3: Make a Contribution to the Twitter Data Collection Framework



## Homework 2: Review Four Web Services

Homework 2 asks you to go and review four of the [RESTful web services that you and your classmates produced for Homework 1](https://github.com/cu-data-engineering-s15/syllabus/wiki/Homework-1-Submissions).

To do this, you need to learn about [issues](https://help.github.com/articles/about-issues/) on Github. Issues allow you to organize tasks and bug reports with respect to a repository. You can learn more about issues via [Github's on-line documentation](https://help.github.com/search/?utf8=%E2%9C%93&q=issue). In particular, take a look at how to [create an issue](https://help.github.com/articles/creating-an-issue/). Once created, the issue can act as a forum to discuss a particular subject, highlight problems, make requests for enhancements, keep track of progress, etc.

In our case, we will use issues to leave an evaluation of the service. What did you like about it? How might the service be improved? Were you able to run the service? Did you learn something new by looking at the code?

Homework 2 will consist of several stages.

### Scan Repositories

Scan the available repos and identify four that you want to review. (Note: You’re not allowed to evaluate your own web service! :smiley:) Look carefully at the issues associated with those repos. If you see at least four **evaluation issues** then look for another repo that has less than four evaluation issues associated with them.

### Reserve Repositories

To reserve a repo for your use in this homework, create an issue with the title “[FIRST_NAME LASTNAME]’s Evaluation”; for example “Ken Anderson’s Evaluation”.

In the initial text of that issue, simply state that you will be creating an evaluation of this repository.

### Download Repositories

Next, download each of the repositories using the *Download ZIP* option that GitHub provides to download the most recent version of the repo’s files as a .zip file. Unpack the .zip file and start reviewing the files. Read the README. Examine the source code and the tests. Try to run the web service if possible.

### Write your Evaluation

Return to the issues you created before and fill them out with your evaluation of each service. You can write the evaluation in one big post or split it across multiple posts (all in the same issue of course), whatever feels best to you. If you want to praise something the authors did, then do so! If you want to criticize something, you can do that too but be constructive in your criticism and make the critique in the knowledge that many people here are writing RESTful services for the very first time.

### (Optional) Make a Pull Request

If you found a bug in one of the repositories that you reviewed or you have a simple enhancement you would like to suggest, you can optionally [fork the repository](https://help.github.com/articles/fork-a-repo/), create a branch, make your changes in the branch, commit the changes (on the branch in your forked repository) and then [create a pull request](https://help.github.com/articles/using-pull-requests/) to report your suggestion/changes back to the original team.

If the team likes your suggestions, they may decide to merge them into their original repo.

### Logistics

Your four evaluations need to be completed (as issues on four separate repositories) by 11:59 PM on Friday, February 13th. If you have questions, send them to Prof. Anderson.

## Homework 1: Simple RESTful service

Write a simple RESTful service like the one that Prof. Anderson presented in lecture on Thursday. You can use the source code from the [Contacts repo](https://github.com/cu-data-engineering-s15/contacts) as inspiration or you can write a service in a programming language / framework that you know better.

Your service should have one model object (what REST calls a *resource*) and respond to GET (display all objects and display one object), POST (create new object), PUT (update an existing object), and DELETE (delete an existing object) requests for that resource. Your simple service should have a set of tests that test each of the endpoints that it supports and a client library that can be used to access the service. Finally, your simple service should make use of a database of some sort to store its data. Your service should be able to be launched in "test mode" or "production mode" and use the appropriate database.

You are encouraged to work in teams on this assignment. You will submit this assignment by creating a public repo on GitHub (commit early! commit often!) and adding Prof. Anderson as a collaborator on it (as well as your team members). Your service is due by 11:59 PM on Friday, January 30th.

## Homework 0: GitHub User Name

Send Prof. Anderson your GitHub user name, so he can add you to the [Data Engineering GitHub Organization](https://github.com/cu-data-engineering-s15) that will, in turn, allow you to edit this wiki and provide access to the repos that we create for the class throughout the semester.