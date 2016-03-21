###Use Case
* [Use Case Diagram](https://drive.google.com/file/d/0B03X9AuXq0EASGoyeHhJWHltT1k/view?usp=sharing)

###Users
* Basic Users (professionals, students, job seekers)
* Businesses/Employers

###User Requirements
* For general users:
    1.  The user must be able to Login and Logout.
    2.  The user has the ability to create and update his or her profile.
    3.  The user can upload documents. (resume, photos)
    4.  The user has the ability to search for people, jobs, interests, companies, alumni, and universities.
    5.  The user is able to keep track of who viewed your profile and get statistics on the number of views.
    6.  The user receives notifications from companies, interests, and people you follow.
    7.  The user has the ability to connect with people. (follow, invite)
    8.  The user is able to create and manage groups
    9.  The user has the ability to post blogs/writings/articles and view/comment on the blogs/writings/articles of others
    10. Communication via invitations and messages is available.

* For businesses:
    1.	Businesses can Login and logout
    2.	Businesses have the function of posting descriptions of available jobs or internships
    3.  Businesses have a recruiter interface allowing for applicant management (contact, accept, decline applicants)
    4.	Connecting businesses to the best employee candidates is available
    5.  The site provides a means for businesses to advertise their services to other businesses
    6.  Businesses have the ability to create a career page as a means of attracting applicants
    7.  Businesses have access to data in order to improve sales or talent search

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
    * The software must contain an efficient sign up, login and logout system.
    * Data in the system that is displayed will be dynamically upgrading.
    * The software will have a database large enough to store all user (General & Employer) data.
    * A normalized database will be required to ensure reliability (Ideally in BCNF).
    * The systems must all have Internet Accessibility (support of all main web browsers).
    * Portability on the software will include IOS apps and Android apps.
    * To further ensure high reliability all errors/notifications must be consistently received.

###System Requirements
* The software will be entirely deployed on Azure (ensure compatibility between all systems).
* It will ideally require a large amount of Memory & CPU for fast processing speeds (i.e, data fetching).
* The software will be implemented using a Client-Server Architecture.
* The systems will be implemented using an Object Oriented Architecture.
* Direct Access File System is required.
* MVC will be used for User Interface Architecture & System Design.

###Non-functional Requirements

* Users should be able to log in, upload documents, and update their profile at any given time.
* Users should be able to have privacy settings for their personal information.
* It should be free to use.
* It should be reliable to use, with occasional downtime for server maintenance.
* Passwords should be hashed and salted for security.
* Webpages should load within a couple seconds.
* It should be accessible for both computers and mobile devices.
* We should have a backup of our information in case it becomes corrupted. Backups should be made once every week.

