# Project Requirements

## Glossary
* Admin: The user that initially created the community or took over from the previous admin, and has additional control over the community. 
* Community: Area that all users of the community can share posts or see other users' posts in the community.
* Data Type: The post structure available for communities to define based on their needs and interests.
* Each user: It can be a basic user or a private user.
* Event: An activity that is planned for a special purpose.
* Moderator: A moderator is a user in the community selected by the admin or another moderator, who has admin privileges for the community.
* Notification: A message that is automatically sent to users about events.
* Policy: a set of ideas or a plan of what to do in particular situations that have been agreed to officially by community or project members.
* Post: The shared thing that other people can see.
* Profile: A page that contains user information.
* User: A person who is registered to the system and is able to use the functionalities of the system.

## 1. Functional Requirements
### 1.1  Functional User Requirements  
* 1.1.1 Sign Up
  * 1.1.1.1 Guests shall be able to sign up as a customer by providing their name, surname, e-mail address, choosing a password and a unique user name.
  * 1.1.1.2 Each user shall have a unique username and password- that contains letters, digits, underscore and symbols-
* 1.1.2 Sign In
  * 1.1.2.1 Users will use this unique username and password combination to log in system.
  * 1.1.2.2  Users shall be able to reset their password in case they forget their password. 
    * 1.1.2.2.1 There shall be a "forgotten password" button which will redirect to the page where the user email has been requested.
    * 1.1.2.2.2 Users shall receive an email with the user specific password recreation link, hence they shall be able to create their new password.
* 1.1.3 Profile  
  * 1.1.3.1 Users shall have a profile page.
  * 1.1.3.2 Each user should be able to choose the communities that they are interested in.  
  * 1.1.3.3 Each user should create a profile about them, that contains information about them.
  * 1.1.3.4 Each user should reveal as much information about them as they want.
* 1.1.4 User Interactions   
  * 1.1.4.1 Each user should be able to follow other users.
  * 1.1.4.2 Each user shall decide if they want to recieve notifications or not.
* 1.1.5 Communities
  * 1.1.5.1 Each user shall create a community, join an existing community or exit a joined community as they want.
  * 1.1.5.2 Users need to be accepted to a community according to a community-defined acceptance policy. (A community might be open to all users or it can accept only the users that got invitation from a member of the community.)
  * 1.1.5.3 Each community has an admin and can have multiple moderators.
  * 1.1.5.4 Community admin or moderators can create special Data Types for the community, which can contain fields of string, number, location or image. 
  * 1.1.5.5 If a user wishes to join an invitation-only community, their application must be approved by an administrator.
  * 1.1.5.6Admins of a community should be able to monitor the posts against unethical and/or illegal contents and take actions accordingly (e.g. banning the member responsible for the post from the community).

### 1.2 Functional System Requirements
* 1.2.1 Notifications
  * 1.2.1.1 System shall provide notifications for users.
* 1.2.2 Search
  * 1.2.2.1 System shall have search box in order for users to search communities or other users for interaction.
* 1.2.3 Community Authorization
  * 1.2.3.1 System shall prohibit users from joining an invitation-only community without an approval.
  * 1.2.3.2 System shall prevent users from accessing a community if their access rights were to be suspended.
* 1.2.4 Recommendation
  * 1.2.4.1 System shall be able to recommend communities and other users to follow based on the interest of the users of the application.

## 2. Non-Functional Requirements

### 2.1 Standards

* Implementation of the system shall be in line with guidelines of [W3C Activity Stream Standart 2.0](https://www.w3.org/TR/activitystreams-core/).
* The semantic tagging shall supported with [wikidata.org](https://www.wikidata.org/wiki/Wikidata:Main_Page).

### 2.2 Security

* 2.2.1 User Information security
    * 2.2.1.1 Password length shall be in the predefined range (8-16) and passwords must not contain non-ASCII characters.
    * 2.2.1.2 Passwords shall be encrypted with SHA256 hash-algorithms before being stored in the database. 
    * 2.2.1.3 Passwords shall include at least one upper case letter.
* 2.2.2 Account Security
    * 2.2.2.1 Respond of confirmation mail is necessary for activating account. 
    * 2.2.2.2 New logins from unrecognized devices shall be sent to the user's email account in order to ensure that the user's account is not 
      stolen and that login is done by the owner of the account.
    * 2.2.2.3 In case of a password change request, the user shall be informed about the request via given contact details and the change is 
      allowed only after the user approves the request.

### 2.3 Performance
* 2.3.1 Response
   * 2.3.1.1 System response time shall be under 1 second in order for the user's flow of thought to stay uninterrupted. 
   * 2.3.1.2 System shall respond to the user in a maximum of 10 seconds. For longer delays, users may want to perform other tasks while waiting for the system to finish so the system should give feedback to users indicating when the system expects it to be done.
   * 2.3.1.3 If a delay in response occurs during an operation using a third-party application, then the user shall be informed about that.
* 2.3.2 Efficiency
   * 2.3.2.1 The system should be able to serve up to 1000 concurrent users.
   * 2.3.2.2 At least, %20 of the system's processing capacity will be available during peak load hours.

### 2.4 Reliability

* 2.4.1 Response Reliability
    * 2.4.1.1 Supported number of concurrent users(1000) shall be scalable as the registered user numbers grow to (100 000).
    * 2.4.1.2 If Crash happens the system shall response with error message.
* 2.4.2 Maintenance Relability    
    * 2.4.2.1 Maintenance schedule indicating unavailability of the system shall be announced at least 1 day before.
    * 2.4.2.2 Maintenance time shall not be longer than an hour.

### 2.5 Privacy

* System shall obey the laws concerning data privacy of its users defined by governments.  
* System shall provide means for detection and report of copyrighted material.
* In case of false copyright claims systems shall provide a mechanism for users to appeal.
* Users shall agree to the User Terms & Policy Agreement.
* Users may agree on Telemetry and Data Collection Agreement. 

### 2.6 Accessibility

* System will be available to access from desktop or mobile devices. 
* System shall be accessible using modern browsers.
* System will be responsive to aspect ratios of devices used to access the system. 
* Platform shall support ASCII and UNICODE characters. 

