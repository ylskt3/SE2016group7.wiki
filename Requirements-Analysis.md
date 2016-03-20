###Use Case
* [Use Case Diagram](https://drive.google.com/file/d/0B03X9AuXq0EASGoyeHhJWHltT1k/view?usp=sharing)

###Users of the software system
* Basic Users (professionals, students, job seekers)
* Businesses/Employers

###Anticipated activities of users (user requirements)
* For general users:
    1.  Login and Logout
    2.  Ability to create and update profile
    3.  Upload documents (resume, photos)
    4.  Searching (people, jobs, interests, companies, alumni, universities)
    5.  Being able to keep track of who viewed your profile and get statistics on the number of views
    6.  Notifications from companies, interests, and people you follow
    7.  Ability to connect with people (follow, friend, like, network)
    8.  Be able to create and manage groups
    9.  Ability to post blogs/writings/articles and view/comment on the blogs/writings/articles of others
    10. Communication via invitations and messages

* For employers:
    1.	Login and logout
    2.	Notifications from whom applied for jobs.
    3.	Function of posting descriptions of available jobs or interns
    4.	Function to contact with the applicants

###Data and Constraints
* For Data collections:
    1.	Account information for general users and employers (username, password)
    2.	Contents of users’ documents (resume, email, phone numbers)
    3.	Data of distribution of jobs
        * Locations of jobs
        * Companies of jobs
        * Specific time of jobs
        * Payoff of jobs
* Constraints (non-functional):
    * Login and logout system.
    * Data dynamically upgrading.
    * Database large enough to store user data
    * Normalized Database to enusre reliability (Ideally in BCNF)
    * Internet Accessibility (support of all main web browsers)
    * Portability (ios apps and android apps)
    * Ensure all errors/notifications are consistently received to further ensure high reliability

###System constraints and requirements
* Entirely deployed on Azure (ensure compatability between all systems)
* Large amount of Memory & CPU for fast processing speeds
* Client-Server Architecture
* Object Oriented Architecture
* Direct Access File System
* Use of MVC for User Interface Architecture & System Design
