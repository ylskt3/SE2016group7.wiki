#Sprint 3 Milestone Targets

###Drilled Down Tasks

**Matt Haruza**
* Primary author of UI mock-ups.
* Secondary author/reviewer of back-end support (database code).

**Yidong Sun**
* Primary author of Organize Github report, Wiki pages author and Back-end support (PHP code).
* Secondary author/reviewer of building the UI and back-end support (database code).

**Trenton Thompson**
* Primary author of data visualization.
* Secondary author/reviewer UI mock-ups & testing documentation.

**Aren Wells**
* Primary author of testing documentation (revisions & edge cases) & back-end support (database code).
* Secondary author/reviewer of back-end support (PHP code).

**Zhihao Zhang**
* Primary author of building the UI.
* Secondary author/reviewer of back-end support.

##Our website

[Pseudo LinkedIn] (http://zzyrdswe.centralus.cloudapp.azure.com/group7/)

####Working pages are: 

* Index page (Login, Logout, Register). To view the pages below, registe and login are needed. 
* Home.page
* Job search page
* Create business page

##Changing Logs

###New UI-mock-ups

* [Simplified Connections Page.png] (https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/Simplified%20Connections%20Page.png)

* [Simplified Jobs Page.png] (https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/Simplified%20Jobs%20Page.png)

* [Simplified Messages Page.png] (https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/Simplified%20Messages%20Page.png)

* [Simplified Notifications Page.png] (https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/Simplified%20Notifications%20Page.png)

* [Simplified Profile Page.png] (https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/Simplified%20Profile%20Page.png)

* [Simplified Stats Page.png] (https://github.com/ylskt3/SE2016group7/blob/master/UserInterface/Simplified%20Stats%20Page.png)

###Website app's php, css, and html added

[Website code] (https://github.com/ylskt3/SE2016group7/tree/master/Website%20code)

###Database tables updates

####Commit Logs

* [For user login] 
(https://github.com/ylskt3/SE2016group7/commit/c12daaa5345da9aa4e1af69ae05b5d563c90a802)

* [Table creation] 
(https://github.com/ylskt3/SE2016group7/commit/09893559c50b75b431349e62ad9bae713bf752f3)

* [Insert, Update, Delete queries] 
(https://github.com/ylskt3/SE2016group7/commit/1940326aa56923dde1823485766085083a0b5028)

###Data Visualization

[The Plans](https://docs.google.com/document/d/1norv3zwyvIpunYMPF4veGL7XGBWJr-xgdGaBiG_uWE8/edit)

###Testing Documentation

####Edge Cases

1. User uploads image (i.e, profile picture, logo) has file size that is too big (one that takes too long for the system to load). Have a file size limit as solution.
2. If a profile has not been viewed then the profile views table has no entries, meaning the data visualization tool has no data to use. Also, number of views and recent views tables will be empty as well. Have an empty graph as a solution.
3. The application deadline for a job posted by an employer expires, so it should be automatically removed as a solution. 
4. A user receives more than 10 notifications, but the notification table only has room for 10 entries. Change the make up of notifications table is currently a best solution.
5. Handling searches to display results in a sorted, and not endless manner. (Also, only allowing filtered searches for related things.) Determine a way to handle searches, and a number of max search results per page.
6. Have errors given for all user input that is empty when not null is a requirement.
7. Have errors given for all user input that exceeds the max length/value of the variable in table.

####Data Visualization


1. We would like to have a bar graph to visualize the amount of views each user’s page has received for the past 30 days. Hovering over a specific bar should show the exact number of views the user’s profile received that day. This should help the user gauge how popular their own profile is, though it won’t show who exactly is viewing their profile.

2. We could do the same thing with jobs or companies if we wanted to, though it would require another table to store that information, similar to how we handle profile views. Jobs with lots of views could have an icon, possibly a fire icon, to show that the job is “hot”, or popular.

3. We could implement a pie graph showing which companies a user is most connected to. The graph’s slices would show the number of people associated to a particular company which the user has made a connection with.



