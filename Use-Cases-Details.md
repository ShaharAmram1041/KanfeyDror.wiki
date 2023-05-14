# Edit the home page
**Name:**
	<br> Edit the home page.

**Brief Description:**
	<br> The administrator will be able to edit information in the home page.

**Actors:**
	<br> Admin.

**Preconditions:**
	<br> Logged in as admin.

**Basic flow:**
	<br> 1) Click on login.
	<br> 2) Enter valid admin user.
	<br> 3) Press on button "send" .
	<br> 4) Change the information.
 	<br> 5) Click on 'Modify'.

**Alternate flow:**
	<br> ----------

**Exception flow:**
       <br> In case of wrong details in the log in  ---> message will pop up alerting of wrong user name.
	<br> The admin edited the content but didn't click on 'Modify' ---> An exeption message wil pop up alerting that the chaneges wern't saved.

**Post conditions:**
	<br> The information's content was modified and saved.


-----------------------------------------------------------------------------------------------------------------------------------------------------
# Make a report
**Name:**<br>
	 Make a report.

**Description:**<br>
	The user can make a report on the website.

**Actors:**<br>
	user.

**Preconditions:**<br>
	  1) fill all the required fields.

**Basic flow:**
	<br>1) The user click on the 'Make a report' button.
    <br>2) The site will open to the user a form to fill.
    <br>3) The user will fill the fields.
    <br>4) The user will click on the 'Send' button.
    <br>5) The site will dispaly a message with a tracking number for this report in order to remain anonymous.

**Alternate flow:**<br>
	--------

**Exception flow:**<br>
	  1) When the user will not fill the required fields and the user will click on 'Send' button, a pop-up will show.


**Post conditions:**<br>
    The user will make the report, the report will enter to the DataBase.


-----------------------------------------------------------------------------------------------------------------------------------------------------
# Delete report on website.
**Name:**<br>
	 delete report on website.

**Description:**<br>
	The administrator will be able to delete reports from the D.B. by using the website.

**Actors:**<br>
	Admin, Database.

**Preconditions:**<br>
	  1) Logged in as admin.

**Basic flow:**
	<br>1) Click on login.
        <br>2) Enter username and password of the legal admin.
        <br>3) Click on the 'manage reports' button.
	<br>4) Table of reports will show up in the site.
        <br>5) The admin will click the 'delete' button that appears on the right side of the table.
        <br>6) The system will issue a message as to whether it intends to delete the information.
        <br>7) The admin will approve, the line containing the report will be deleted.


**Alternate flow:**<br>
	--------

**Exception flow:**<br>
         <br> 1) In case of wrong details in the log in  ---> message will pop up alerting of wrong user name. 
          <br>2) In case that the admin will not click on the approve of the deletion ---> the information will not be deleted and the line remain as usual in data base. 


**Post conditions:**<br>
    The wanted line / wanted data will be delete from the database.


-----------------------------------------------------------------------------------------------------------------------------------------------------
# Login
**Name:**<br>
	 Login.

**Description:**<br>
	The association members and the administrator will have the ability to enter the website by user name and password.

**Actors:**<br>
	Administrator and the members of the assocation.

**Preconditions:**<br>
	  Must be a member of the association.

**Basic flow:**
	<br>1) Open the website.
	<br>2) Insert username and password.
	<br>3) Optional: check box of keep me signed in.
	<br>4) Press login.

**Alternate flow:**<br>
	--------

**Exception flow:**<br>
	  1) If the user insert a wrong password/username, the website will inform the user and won't let him enter.


**Post conditions:**<br>
    The user will get access to the data base.

<br><br>


