###Use Case
* [Use Case Diagram](https://drive.google.com/file/d/0B03X9AuXq0EASGoyeHhJWHltT1k/view?usp=sharing)

###Users
* Basic Users (professionals, students, job seekers)
* Businesses/Employers

###User Requirements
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

* For businesses:
    1.	Login and logout
    2.	Function of posting descriptions of available jobs or internships
    3.  Recruiter interface allowing for applicant management (contact, accept, decline applicants)
    4.	Connecting businesses to the best employee candidates
    5.  Provide a means for businesses to advertise their services to other businesses
    6.  Ability to create a career page as a means of attracting applicants
    7.  Allow access to data in order to improve sales or talent search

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
* The software will be entirely deployed on Azure (ensure compatability between all systems).
* It will ideally require a large amount of Memory & CPU for fast processing speeds (i.e, data fetching).
* The software will be implemented using a Client-Server Architecture.
* The systems will be implemented using an Object Oriented Architecture.
* It will require a Direct Access File System.
* The use of MVC for User Interface Architecture & System Design will be crucial.
