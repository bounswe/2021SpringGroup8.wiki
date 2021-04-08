# Project Requirements

## Glossary
* Admin of a community: A person Who controls the community.
* Basic user: A person who is registered the system and able to use functionalities of system.
* Community: Area that all users of community can share posts or see other users posts in the community.
* Each users: It can be a basic user or private user.
* Event: An activity that is planned for a special purpose.
* Notification: A message that is automatically sent to users about events.
* Policy: a set of ideas or a plan of what to do in particular situations that has been agreed to officially by community or project members.
* Post: The shared thing that other people can see.
* Private user: in addition to basic user private users' post can't seen by other users whic are not follower of this person.
* Profile: A page contains user informations.

## 1. Functional Requirements
### 1.1  Functional User Requirements  
* Each user shall have a unique username and password- that contains letters, digits, underscore and symbols- when sign into the system.
And they will use these unique username and password to login system.  
* Each user should choose types of events that she/he is interested in.  
* Each user should create a profile about them, that contains information about them.
* Each user should reveal as much informations about them as they want.  
* Each user should be able to follow other users.
* A private user should be seen only by its followers.
* Each user shall decide if they want notifications or not.
* Each user should create community, join an existing community or exit a joined community as they want.
* Users need to be accepted to a community according to a community-defined acceptance policy. (A community might be open to all users or it can accept only the users that got invitation from a member of the community.)
* Each community has one or more administrators.
* If a user wishes to join an invitation-only community, their application must be approved by an administrator.
* Admins of a community can decide on who are able to share contents in the community (every member or some selected members).
* Admins can decide on who can invite other users to invitation-only communities.
* Admins of a community should be able to monitor the posts against unethical and/or illegal contents and take actions accordingly (e.g. banning the member responsible for the post from the community).
### 1.2 Functional System Requirements
* System shall provide notifications for users.
* System shall have searchbox in order for users to search communities or other users for interaction.
* System shall prohibit users from joining an invitation-only community without an approval.
* System shall be able to recommend communities and other users to follow.
## 2. Non-Functional Requirements

### 2.1 Standards

* Implementation of the system should be in line with guidelines of [W3C Activity Stream Standart 2.0](https://www.w3.org/TR/activitystreams-core/).
* The semantic tagging should be supported with [wikidata.org](https://www.wikidata.org/wiki/Wikidata:Main_Page).

### 2.2 Security

* Each user's username and password need to be valid.
* Password length need to be in predefined range and passwords must not contain non-ASCII characters. 
* Passwords should be encrypted with necessary hash-algorithms before being stored in database. 
* Database should be secure in case of cyber attacks.
* In order for account to be activated confirmation email must be responded by user. 
* New logins from unrecognized devices should be sent to user's email account in order to ensure that user's account is not stolen and that login is done by the owner of the account.
* In case of a password change request, the user should be informed about the request via given contact details and the change is allowed only after the user approves the request.

### 2.3 Performance

* Ideally system should respond to the user within 1 second in order for user's flow of thought to stay uninterrupted. 
* System should respond to the user in maximum of 10 seconds. For longer delays users may want to perform other tasks while waiting for the system to finish so system should give feedback to users indicating when the system expects it to be done.
* If a delay in response occurs during an operation using of a third party application, then the user should be informed about that.


### 2.4 Reliability

* Supported number of concurrent users should be scalable as the registered user numbers grow.
* Crash reports should be sent in case of crash if the user had not opted out. 
* Maintenance schedule indicating unavailability of the system should be announced earlier.
* Maintenance time should not be longer than an hour.

### 2.5 Privacy

* System should obey the laws concerning data privacy of its users defined by governments.  
* System should provide means for detection and report of copyrighted material.
* In case of false copyright claims systems should provide mechanism for users to appeal.
* Users should agree to User Terms & Policy Agreement.
* Users may agree on Telemetry and Data Collection Agreement. 

### 2.6 Accessibility

* System will be available to access from desktop or mobile devices. 
* System should be accessible using modern browsers.
* System will be responsive to aspect ratios of devices used to access the system. 
* Platform should support ASCII and UNICODE characters. 

