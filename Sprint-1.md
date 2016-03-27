##Database

* [ERD](https://drive.google.com/file/d/0B4Aq_FHGb-AaaUt1Tll2cDhMc0U/view?usp=sharing)

* [Database tables](https://github.com/ylskt3/SE2016group7/blob/master/Database/SEteam7DB.sql)

* [Implement DB by insert data for development](https://github.com/ylskt3/SE2016group7/blob/master/Database/testDB.sql)

* [Database connection](https://github.com/ylskt3/SE2016group7/blob/master/Database/DBconnection.php)

##User Interface

* [Login page](https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/Login%20page.jpg)

* [Users page](https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/User%20page.jpg)

* [Employers page](https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/employer%20page.jpg)

* [Search page](https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/Search%20page.jpg)
  
* [Jobs page](https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/Post%20page.jpg)

##Testing Overview

####Tests for Verification
 1. User Acceptance Testing
 2. Unit Testing
 3. Integration Testing
 4. Scalability Testing

####User Acceptance Testing
#####User Requirements
* For general users:
 1. Verify that a user can login with given credentials and that such credentials are stored correctly in the database. Also, verify that the same user can logout of the system and page refreshing/going back will not allow user to login back. (Ensure session variables or cookies are correctly used for this).
 2. After the creation of a profile, ensure the given profile will appear on the system and can be directed to by any user. Also, verify that info pertaining to the profile is stored correctly in the database and that all profiles follow same structure pertaining to appearance. Verify updates to profile appear to all users and corresponding data is also updated in the database. Create and update multiple profiles and snure results are consistent and correct.
 3. Verify that documents such as resume are correctly uploaded and stored. Such as resumes and photos.
 4. Verify that the system is correctly detecting keywords in the database to display the correct information of a search, whether it is for people, jobs, interests, companies, alumni,and universities. Also, ensure searching does not alt33er data in the database, and that errors are displayed at correct times for unvalid searches. This will be done by performing searches on the system and documenting the results and compare to what should be expected.
 5. Verify that our given data graphing/statistics are correctly displayed on the users’ profile. Ensure that these are correctly updated, stored, and not affected by viewing ones own profile. Also, verify that our system correctly links the user to the other users’ profiles of those who have viewed their profile.
 6. Verify that users receive notifications and that notifications are correstly cleared after viewing, without clearing the content of the notifcation to ensure users can look back at previous things they were notified about, without still having a notification for it.
 7. Verify users can follow all other users regardless of type, and can invite other users to follow them. Will be ensured by testing that users receive notifications for follows and invites, and that the list of followers is correctly updated for each user in the database.
 8. Ensure that groups are successfully when desired and that the creator(s) of the group can successfully add other users to the group. When managing the group, verify that updates are made visible to all users of the group and the database reflects this data updation. Only creators of the group should be able to manage the group, or be able to give other users the ability to manage the group.
 9. Verify blogs/etc are viewable to all users that request viewing the given blog/etc, and that the data in blogs is successfully represented in the database. This includes all comments of the blog/etc as well.
 10. Verify that messaging system by ensuring messages show up in users’ notifications and that all users can send messages correctly to all other users.

* For businesses:
 1. Same as general user login/logout tests.
 2. Verify that jobs are posted correctly (ie, can be searched for and viewed by all users) and ensure that descriptions of jobs/internships show up in the businesses profile, and that the database is correctly updated when new jobs and job descriptions are posted to their profile.
 3. Verify that recruiter interface is working correctly by ensuring users can successfully apply for positions on the businesses’ profile, and that the business receives notifications for all applications as well, where they can accept or decline. Users should be able to successfully contact businesses on this interface as well, thus the database should always have correct contact info stored for all businesses.
 4. Verify that top candidates for positions are listed for every business, done by enusring a correct algorithm is in place to calculate top candidates and that these are successfully listed in order and can be contacted by businesses if they deem it nessecary.
 5. Verify that businesses can successfully communicate with each other, and advertisements of services to other businesses show up as notifactions and allow the recieving business to perform an action to continue to recieve advertisments from the given business.
 6. Verify that a career page can be created and that the structure of this page can be altered by business users. Ensure that data corresoding to the career page is successfully stored in the database.
 7. Verify that data gathering techniques successfully gather data and display this data to business users.

####Integration Testing

* Integration testing will be performed in depth after the completion of Sprint 1 in the following ways:
 1. Verify the database has been successfully created and that all other components of the system can communicate with the database, and that the controller has the ability to alter data in the database.
 2. Verify that all changes made by the user in the controller will thus be sent to the model, and represented in the view.
 3. Ensure all components set up on Azure are working and communicating correctly and can be accessed by all members of the group.
 4. Most essentially, ensure communication with the MVC is working as it should.
 5. And more which will be added if need be...

####Unit Testing

* Tests per class:

#####User
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring users can set a full name, username, profile picture, email, preferences, location, industry, summary, groups, followers, and connections while creating a profile for the first time. In addition, users should then be able to update all the afore mentioned values. 
 2. Should also be able to set messages, comments, blogs and get notifications.
 3. Ensure users can add experience, education, skills & endorsements, languages, certifications, groups, or followers. Thus the user class must be related by a “has-a” relationship to “Group” and “Follower” in the class diagram. 
 4. Should be able to update (set and get) values in afore mentioned classes as well, as well as add them to profile.

#####General User
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring users can set a resume and job wishlist.
 2. Must be related to “User” by a “is-a” relationship.

#####Business
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring the business class can set an advertisement, recruiter interface, and career page. Should be able to update these as well.
 2. Must be related to “User” by a “is-a” relationship and “Job” by a “has-a” relationship.
 3. Must be able to add a Job object.

#####Job
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring the job class can set industry, title, location, description of duties, experience needed, and how to apply. Must be able to update these values if need be as well.
 2. Must be related to “Business” by a “has-a” relationship.

#####Experience
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring experience class can set title, location, time held, and description of duties. Experience class should be able to update all these values as well.
 2. Must be related to “User” by a “has-a” relationship.

#####Previous Job
 1. Same verification of experience setters and getters, with the addition of company name.
 2. Verify a “is-a” relationship with “Experience”.

#####Previous Research/Club
 1. Same verification of experience setters and getters, with the addition of university name.
 2. Verify a “is-a” relationship with “Experience”.

#####Education
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring education class can set and update university name, dates attended, major, minor, area of emphasis, gpa.
 2. Ensure a “has-a” relationship with “User”.

#####Skill
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring skill class can set and update name (potentially type).
 2. Ensure a “has-a” relationship with “User”.

#####Language
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring language set name, experience level (proficiency). Should be able to update both of these values as well.
 2. Ensure a “has-a” relationship with “User”.

#####Certification
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring the certification class can set name, type, authority, license number, url, and dates. Certification should be able to update these as well.
 2. Verify a “has-a” relationship with “User”.

#####Message
 1. Verify that setters and getters establish and gather values correctly. Done by ensuring the message class can set sender, receiver, subject, and body.
 2. Verify a “has-a” relationship with “User”.


####Regression Testing

* Regression testing will be performed in depth after the occurrence of the first bug or change in the following way:
 1. Verify an error or change within the system.
 2. Document the bug/change. If just a change in the system proceed to step 6.
 3. Apply a fix to the faulty component.
 4. Test whether the problem is fixed.
 5. If fixed document the fix otherwise repeat step 3.
 6. Test the system with the fixed/changed component.
 7. If the system fails, based on the situation, either repeat step 1 or 3.
 8. If the system runs without error document the new version of the system.