# FRONTEND
## Welcome Page

Application directly starts with welcome page. On the top bar users can see communities, sign up and login buttons. Users can navigate thorugh application using top bar.

## Sign Up

Users can click sign up button on top bar to navigate sign up page. User can sign up to the system by filling the fields in the sign up page. After sign up succesfully user is redirected to login page.

## Login 

Users can navigate to login page either using top bar or automatically redirected after succesfully sign up. Users can login using their username and password. After usccesffully login, user is redirected to profile page.

## Profile Page

If a user is succesfully signed in, user is redirected to profile page. Users also can navigate to profile page using top bar after succesfully loging in. Users can fill their information and update their information in profile page. Moreover, users can see their subscribed communities and created communities by clicking respective buttons. Users also unsubscribe or delete communities from same area. To create a community, users can click on create community button and create a community.

## Communties Page 

Users can navigate to communities using top bar by clicking "Commmunities" button. Then users will be redirected to communities page and all communities will be listed in communities page with community title, description and creator. Users can either search a community using search field in the page or go to a community.

## Community Page

Users can navigate to community page either from their profile by clicking subscribed or created communities or by clicking "Go To Community" button in communities page in community listing object.

In the right side of the page user can see related tags, description of the community and the creator. 

Users can subscribe to community by clicking subscribe button on the top of page right next to community avatar.

Commnity posts are listed in community page and user can see post title and creator on the listing object. Users can click on the post object to see details

Users also create posts for the community using right buttom button if they are subscribed to community. Also if the user is the creator of the community she can create datatype using same button but different choise. Then user will be redirect to either create post page or create data type page according to their choose.

Moreover, users can search for a post by either the title of the post in the community using search field, or clicking advanced search button right next to search field to make an advanced search in posts in the community. User can spesify data type and field values for searched posts. The unfilled fields will not be considered during advanced search. There are comparetors used for integer field where users can spesify some range for the field.

## Post Details page

Users can see the details of the post by clicking the post on the community page. If the post has location field than users can see the location on the map.

## Create Post Page.

Users also create posts for the community using right buttom button if they are subscribed to community. After clicking button they will be redirected create post page. In the create post page subscriber can choose in which data type they want to create post. By filling the form and clicking submit button users can create and share the post.

## Create Data Type

if the user is the creator of the community she can create datatype using same button but different choise. Then user will be redirect to create data type. In the data type creation page creator of the community can dynamically add and remove fields for the data type he is being created. Also data type name must be spesified. There are 4 types of fields, which are string, int, bool and locaiton. Creator need to spesify field name and field type for every field. By clicking submit button creators can create data type and after succesffully data type creation creator is redirected automatically to community page. 

# MOBILE
## Login-Signup 
After the mobile application is started, users can login or sign up.
To login, users must enter his/her username and password.
To sign up, users have to enter username, email, password, name and surname. Location, Profile Picture link and birthdate are optional. Profile Page feature is not implemented at all.

## Home
In the Home(aka Welcome) Page user can navigate to 3 pages. My Profile Page, My Communities Page, All Communities Page. And a user can  Log Out by clicking the LogOut button.

## My Profile
In the My Profile Page, a user can see her/his information. And users can change their information by clicking the button on the top-right of the page. After they click that button, a pop-up screen opens where users can provide new information. After clicking the ok button(which is green and has a tick symbol on itself) the user will be directed to My Profile Page again. And to see changes, the user has to click the Refresh button which is on the top-left part of the page. 

## My Communities
In My Communities Page, users can see communities that he/she created or subscribed to. Users can also search a certain community by clicking the Search button in the bottom panel of the page. And if the user clicks the details button in any community, she/he will be directed to that Community Page.

## All Communities
In the All Communities Page, users can see all Communities that have been created by anyone. Users can also search a certain community by clicking the Search button in the bottom panel of the page. And if the user clicks the details button in any community, she/he will be directed to that Community Page.

## Community Page
In a Community Page, users can subscribe to that community, see all posts in that community, see information about that community, create posts in that community if they are subscribed, show the fields of the community in the currently selected dataType and perform advanced search in the posts of that community. If the user is the creator of that community, she/he can Create DataType(aka PostType) for that community and also can delete that community.
- To create a Data Type, the user must click the CREATE DATATYPE button. After the user clicks that, a new page opens. In that page users can create DataType by adding variables(fields) and their types. Users can add as many fields as they want in 5 categories, which are str, int, bool, location and dateTime. After adding fields, users either can reset the fields by clicking the reset button or can click a green plus button which will add the DataType to the current community. If the user clicks the red X button, no actions will be performed and the user will be directed back to the community page.
- To create a post in that community, the user must first select a DataType from the spinner which is in the top-right part of the page. After selecting a DataType there, the user can see fields of that Datatype if he clicks the SHOW FIELDS button, and the user can create a post in that datatype. User has to click the create post button on the bottomPanel of the page. User will be directed to a new page, where he/she can create a post. To do that the user must fill all the values for all fields in that PostType. After that user can reset the fields or upload that post to the community by clicking the green plus button. Or abort the page by clicking the red X button.
- To perform Advanced Search inside posts of a community, the user must click the Search button on the bottom part of the Community page. After clicking the button, the user will be directed to the search page. In that page user must;
     * Choose Data Type. That will filter Posts which have selected DataType.
     * Choose a Field. There will be available fields of selected Data Type. Users must select one to search posts according to that filter.
     * Choose Filter Type. Users must select one comparison type to filter posts. Such as “search text” or “greater than” vs. .
     * Enter Filter Query. Users must enter a value to filter posts. For example if “search text” is selected as Filter Type, the posts that have entered query inside of that selected field will be returned. Or if “greater than” is selected as Filter Type, the posts whose selected field is greater than the entered value will be returned. After that users can add that Filter. And users can add as many filters as they want. 
     * After the user adds all Filters, he/she can click the search button, he/she will  see filtered posts.

- To see a specific post, users must click the View Post button. That button will direct the user to the Post Page.

## Post Page
In the Post Page, the user can see all information about the post. He can click the map button if the post has a location field. That button will show a Maps Page which will be centered in post location.


