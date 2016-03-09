## Software Development Plan (SDP)
### 4.1 Plan Introduction
This Software Development Plan provides the details of the planned development for _The Gurvich App_ which provides an iOS native mobile application for the Gurvich Museum.

The development of this application intends to create a strong digital presence such that people would want to visit the museum at some point. Furthermore, the mobile app aims to bring the digital era to the Gurvich Museum in accordance with the standards of some of the most renown museums worldwide.

Users of The Gurvich app will be able to hear from artists and curators, plan their visit, and see a calendar of events and exhibitions. The content will be curated for both adults and children.

**4.1.1 Project Deliverables**
* **Firebase Database (2/10/16)**  
The Firebase database stores all the information regarding to collections, exhibits, works and location of these works.

* **Database Managment Web Interface (DMWI) (3/2/16)**  
Database Management Web Interface which allows authorized users from the museum staff to populate database -works catalog- from the browser
 * Admin Access (3/2/16)
  Only admin users of the museum are allowed to post to the database.
 * Guest Access (3/2/16)
   Non admin users of the museum are not allowed to post to the database, but are allowed to query it.

* **iOS Application  (4/5/16)**  
The iOS Application will allow users to hear from artists and curators, plan their visit, and see a calendar of events and exhibitions. The content will be curated for both adults and children.

 * Homepage (3/15/16)  
Welcome page for the application. Contains basic information about the museum.
 * Adult Visitor Page (3/29/16)
   * Museum Map  
TBD based on client's specifications.
     * Permanent and Temporary Collections  
TBD based on client's specifications.   
 * Child Visitor Page (4/5/16)
   * Visit  
TBD based on client's specifications.
     * Trivia  
TBD based on client's specifications.

### 4.2 Project Resources
Resources are elements which must be managed, but will assist in the completion of the project. In the following subsections, describe as completely as possible all of the different resources that will be used during development.

**4.2.1 Hardware Resources**
* iPhone 5 
 * 32 GB 
 * iOS 9.2.1
* iPad
 * 16 GB 
 * iOS 9.2.1
* MacBook Pro 
  * MacBook Pro (Retina, 15-inch, Mid 2015)
  * OS X Yosemite Version 10.10.3
  * Processor: 2.8 GHz Intel Core i7
  * Memory 16 GB 1600 MHz DDR3

**4.2.2 Software Resources**
* Adobe Photoshop  -  Version 13.0.6 (13.0.6 20131025.r.54 2013/10/25:21:00:00) x64
* Amazon Simple Storage Service (s3)
* Apple Xcode  -  Version 6.4 (6E35b)
* Google Chrome -  Version 48.0.2564.116 (64-bit)
* Firebase - Version 2.4.1
* Sublime Text 2  -  Version 2.0.2, Build 2221

### 4.3 Project Organization
The project is divided into four major units or 'teams', if it were a group project: Research and Development (R&D), Database Infrastructure (DI), Mobile Development (MD) and Testing & Debugging (T&D). 

The Research and Development (R&D) unit is in charge of the bulk of the research work in terms of elucidating and discussing with the client projects needs and goals as well as finding the suitable technologies to satisfy these needs and accomplish these goals.

The Database Infrastructure (DI) unit is responsible for developing a non-relational database system that meets the specifications of the client, as well as designing and implementing a Database Management Web Interface which allows authorized users from the museum staff to populate database -works catalog- from the browser.

The Mobile Development (MD) unit has as its responsibility seeing the development of the mobile application from end to end. Using the database created by the DI unit, this team will make sure the mobile application meets all the requirements specified by the client while also being aesthetically pleasing. 

The Testing & Debugging (T&D) is in charge of making sure every deliverable goes through under extensive testing and reporting any errors to the corresponding team.

### 4.4 Project Schedule
This section provides schedule information for the _The Gurvich App_ project. The full details will be broken down into the following sections.

**4.4.1 PERT / GANTT Chart**   
![GANTT Chart 001](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/Gantt001.png)
![GANTT Chart 002](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/Gantt002.png)


**4.4.2 Task / Resource Table**   
![Task/Resource Table](https://github.com/joaquinloustau/gurvich/blob/master/cmsi402/Tasks-Resources.png) 