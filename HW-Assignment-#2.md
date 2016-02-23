# Problems from Ch. 5 and Ch. 6

### Problem 5.1, Stephens page 116
A component-based architecture (CBA) regards the system as a collection of loosely coupled components that provide services for each other.  A service-oriented architecture (SOA) is similar to a CBA  except the pieces are implemented as services, with a service being a self-contained program that runs on its own and provides some kind of services for its clients. 
***
### Problem 5.2, Stephens page 116
‘It will display high scores stored on the phone, not in an external database.’ The characteristics of this application seem to suggest that everything is built into a single program, and there’s no need for complicated communication across network, thus making a monolithic architecture a sensible possibility. This is further supported by the complexity of the application –it seems extremely plausible that a single programmer or team is working on the code. 

Another possibility would be to use a data-centric or database-centric architecture. Data-centric architectures are particularly suitable when using tables instead of hard-wired code to control the application or when using stored procedures inside the database to perform calculations and implement logic based on these calculations. These scenarios could certainly accommodate the needs of the ‘tic-tac-toe’ application, which is clearly a rule-based one. 

This phone application is self-contained, so there is no need for a client-server, multitier, component-based or service-oriented architectures. They could certainly be used, but are definitely not necessary. 

***
### Problem 5.4, Stephens page 116
The most significant –and challenging- aspect of this program is that it must have the ability to let users **play against each other over an Internet connection.** Unlike the ‘tic-tac-toe’ application from the previous question, there is no artificial intelligence (no computer player) involved. Instead, the interactions are between two human players.  

In the first question, one described the characteristics of a service-oriented architecture (SOA). One precision that was not made, however, was that these services are sometimes implemented as web services. Web services are simply programs that satisfy certain standards, so they are easy to invoke over the Internet. In this particular scenario, web services could be used to allow the two users to communicate over the Internet. 

In addition to this, this application could also be classified as rule-based. A rule‐based architecture uses a collection of rules (chess rules) to decide what to do next. These systems are sometimes called expert systems or knowledge‐based systems.
 
Finally, the application remains self-contained, and therefore a monolithic architecture would also prove to be adequate. In conclusion, the chess application will be a monolithic, rule-based service oriented application. 

***
### Problem 5.6, Stephens page 116
First and foremost, one should revise the specifications of the ClassyDraw application in order to select the most adequate database structure and maintenance.  The ClassyDraw is a fictional drawing program similar to MS Paint that allows users to draw line segments, ellipses, polygons, text, and other shapes. The big difference is that ClassyDraw represents each shape you draw as an object that you can later select, move, resize, modify, and delete. 

After revising these specifications, one is able to notice that the ClassyDraw application relies, in fact, more on operating systems tools than on database structures. These operating system tools include creating and deleting files, and also saving progress as the user edits the file –temp files. The user can therefore just save all the objects in different files, and be able to perform maintenance quite seamlessly. 
***
### Problem 5.8, Stephens page 116
![State Machine Diagram Floating Point](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/problem5.8.png)

Credit: http://people.engr.ncsu.edu/efg/210/s99/Notes/fsm/
***
### Problem 6.1, Stephens page 138
The program represents drawn objects as (you guessed it) objects, so it needs classes such as Rectangle, Ellipse, Polygon, Text, Line, Star, and Hypotrochoid.
These classes draw different shapes, but they also have a lot in common. They all let you click their object to select it, move the object to the top or bottom of the drawing order, move the object, and so forth.


| Property       | Classes   | 
| -------------  |:---------:| 
| frontColor     | all       | 
| backColor      | all       | 
| upperLeft      | all       | 
| width          | all       | 
| height         | all       | 
| fontFamily     | text      | 
| fontStyle      | text      | 
| fontSize       | text      | 
| numberOfPoints | star      | 
| lineThickness  | rectangle, ellipse, star, line | 
| fillColor      | rectangle, ellipse, star | 

***
### Problem 6.2, Stephens page 138
![Shape Classes in ClassyDraw application](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/problem6.2.png)
***
### Problem 6.3, Stephens page 139
![Inheritance Hierarchy Business Classes](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/Problem6.3.png)
***
### Problem 6.6, Stephens page 139
![Modified Inheritance Hierarchy Business Classes](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/Problem6.6.png)