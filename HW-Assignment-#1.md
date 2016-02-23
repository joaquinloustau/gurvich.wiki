# Problems from Ch. 1 through Ch. 4

### Problem 1.1, Stephens page 12 
The basic tasks that all software engineering projects must handle are:

1. Requirements Gathering
2. High-Level Design
3. Low-Level Design
4. Development
5. Testing
6. Deployment
7. Maintenance
8. Wrap-up

***
### Problem 1.2, Stephens page 12
a. Requirements Gathering
Find out what the customers want and what the customers need.

b. High-Level Design
Specify what the pieces do and how they should interact, but it should include as few details as possible about how the pieces do their jobs.

c. Low-Level Design
Provide more detail about how to build the pieces of the application so that the programmers can actually implement them.

d. Development
Write code to implement the application.

e. Testing
Try to detect any flaws or bugs.

f. Deployment
Roll out software to the users.

g. Maintenance
Implement bug fixes, additions, enhancements, and new features.

h. Wrap-up
Evaluate the project history to determine what went right and what went wrong so that you can repeat the good things and avoid the bad things in future projects.
***

### Problem 2.4, Stephens page 26
![Google Docs](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/Problem2.4.png)
***
### Problem 2.5, Stephens page 26
JBGE stands for Just Barely Good Enough. The idea is that if you provide too much documentation, you end up wasting a lot of time updating it as you make changes to the code and therefore you should not write any more code documentation or comments than absolutely necessary.
***
### Problem 3.2, Stephens page 51
![Critical Path A](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/Problem3.2.png)
![Critical Path B](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/Problem3.2.b.png)
The critical path for this piece of the game includes tasks G, D, E, M, and Q. The total expected duration is 32 days.
***
### Problem 3.4, Stephens page 51
![Gantt Chart](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/Problem3.4.png)

***
### Problem 3.6, Stephens page 51
One can handle deus ex machina problems the same way one handles the problems described in the “Expect the Unexpected” section, such as personal emergencies or sick days. A possible approach to this sort of unpredictable problems is to add tasks at the end of the queue to account for completely unexpected problems. When one of these problems does occur, we insert the ‘unexpected problem’ time slot into the schedule.
***
### Problem 3.8, Stephens page 51
The biggest mistake you can make while tracking tasks is ignore the problem of a task that slips. At a minimum, you need to pay closer attention to the task so that you can take action if it’s in trouble.

The second biggest mistake you can make while tracking tasks is to pile extra developers on the task and assume they can reduce the time needed to finish it. Adding someone with appropriate expertise to a task can sometimes help, but it takes time for new people to get up to speed on any task, so you shouldn’t just throw more bodies at a task and hope that’ll help.
***
### Problem 4.1, Stephens page 82
The five characteristics of good requirements are clear, unambiguous, consistent, prioritized, and verifiable.
***
### Problem 4.3, Stephens page 82
**Business**

a. Allow users to monitor uploads/downloads while away from the office.

**User**

b. Let the user specify website log-in parameters such as an Internet address, a port, a
username, and a password.  
c. Let the user specify upload/download parameters such as number of retries if there’s a
problem.  
d. Let the user select an Internet location, a local file, and a time to perform the upload/ download.  
l. Let the user empty the log.  
m. Display reports of upload/download attempts.  
n. Let the user view the log reports on a remote device such as a phone.  
o. Send an e-mail to an administrator if an upload/download fails more than its maximum retry number of times.  
p. Send a text message to an administrator if an upload/download fails more than its maximum retry number of times.  

**Functional** 

b. Let the user specify website log-in parameters such as an Internet address, a port, a
username, and a password.  
c. Let the user specify upload/download parameters such as number of retries if there’s a problem.  
d. Let the user select an Internet location, a local file, and a time to perform the upload/ download.  
j. Perform scheduled uploads/downloads.  
k. Keep a log of all attempted uploads/downloads and whether they succeeded.  
l. Let the user empty the log.  
m. Display reports of upload/download attempts.  
n. Let the user view the log reports on a remote device such as a phone.   
o. Send an e-mail to an administrator if an upload/download fails more than its maximum retry number of times.   
p. Send a text message to an administrator if an upload/download fails more than its maximum retry number of times.  

**Nonfunctional**

e. Let the user schedule uploads/downloads at any time.
f. Allow uploads/downloads to run at any time.
g. Make uploads/downloads transfer at least 8 Mbps.
h. Run uploads/downloads sequentially. Two cannot run at the same time.
i. If an upload/download is scheduled for a time when another is in progress, the new
task waits until the other one finishes

**Implementation**

All the categories include at least one requirement except for implementation requirements. You might need to buy new hardware to support the application, but it is more likely than not, that you are currently carrying out uploads/downloads, and therefore there would be no implementation requirements.

***
### Problem 4.9, Stephens page 83-84

* Time limit (W): Limit players’ time to complete the gam.
* Different difficulty levels (C): Mr. Bones’ application could allow users to pick a skill level, based on frequency of the word, or even length of the word.
* Scoring (S): Mr. Bones’ application could calculate a score based on speed, missed attempts, etc. and scores could be kept so users can try to beat each other or themselves (historic high scores).
* Customize Font (C): Mr. Bones’ application could allow users to pick different fonts for the game.
* Customize backgrounds (C): Mr. Bones’ application could also let the users pick different backgrounds.
* Ads (M): I currently work in the ads team for my internship and know of their importance in revenue. 
