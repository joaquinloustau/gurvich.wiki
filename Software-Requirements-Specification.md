## 5. Software Requirements Specification for The Gurvich App
### 5.1 Introduction
The system being designed is a native iOS app for the Gurvich Museum in Montevideo, Uruguay. The objective behind the Gurvich app is to enable users to take The Gurvich Museum wherever they go. Users of The Gurvich app will be able to hear from artists and curators, plan their visit, and see a calendar of events and exhibition, among other things

The remainder of this document is structured as follows: Section 5.2 contains Functional Requirements, Section 5.3 contains Performance Requirements, Section 5.4.1 contains Development Environment Requirements and Section 5.4.2 contains Execution Environment Requirements. 

### 5.2 Functional Requirements
**5.2.1 Graphical User Interface**   
5.2.1.1 The Graphical User Interface (GUI) shall provide a menu system to access all functions of the application.   
5.2.1.2 The GUI shall accept gestures on phone's screen.   
5.2.1.3 These gestures shall be intuitive and not demand any effort by the user. 

**5.2.2 Database Management Web Interface**   
5.2.2.1 The Database Management Web Interface (DMWI) shall be displayed in a web page.  
5.2.2.2 The DMWI shall use normal Hypertext Markup Language (HTML).  
5.2.2.3 The DMWI shall implement some mechanism of authentication of users.   
5.2.2.4 THE DMWI shall consist of two separate pages, one for authorized users and one for unauthorized ones.  
5.2.2.5 The Database Management Web Interface shall allow authorized users to add elements (i.e. paintings) to the database.   
5.2.2.6 The Database Management Web Interface shall allow authorized users to upload photos of paintings to Amazon Simple Storage Service (s3)   
5.2.2.7 The Database Management Web Interface shall allow unauthorized users to make queries of the 'works' database.

### 5.3. Performance Requirements
5.3.1 Search Results Return Time
5.3.1.1 The application shall return the first 5 results of similar works within 8 seconds of the request.

### 5.4. Environment Requirements
**5.4.1 Development Environment Requirements**
```
Category           Requirement
----------------   -----------------
  IDE                Xcode, Sublime
  DBMS               Firebase
  Storage            Amazon Simple Storage Service (S3)
```
**5.4.2 Execution Environment Requirements**
```
Category           Requirement
  ----------------   -----------------
  Operating System   iOS
  Hardware           iPhone mobile phone
```