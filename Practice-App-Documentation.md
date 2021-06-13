# 1./getrandommealrecipe/
## Definition:
* Users can get the random meal recipe. Recipe includes name of meal, meal category, meal area and recipe of meal.
* [TheMealDB API](https://www.themealdb.com/api.php) is used to get data. Then those data stored in our database for further reference.
## Query Parameters:
### none because it returns random meal recipe

## Example Returns: 
<details>
<summary>random1</summary> 
meal_name: Battenberg Cake<br>
meal_category: Dessert<br>
meal_area: British<br>
meal_recipe: Heat oven to 180C/160C fan/gas 4 and line the base and sides of a 20cm square tin with baking parchment (the easiest way is to cross 2 x 20cm-long strips over the base). To make the almond sponge, put the butter, sugar, flour, ground almonds, baking powder, eggs, vanilla and almond extract in a large bowl. Beat with an electric whisk until the mix comes together smoothly. Scrape into the tin, spreading to the corners, and bake for 25-30 mins – when you poke in a skewer, it should come out clean. Cool in the tin for 10 mins, then transfer to a wire rack to finish cooling while you make the second sponge. For the pink sponge, line the tin as above. Mix all the ingredients together as above, but don’t add the almond extract. Fold in some pink food colouring. Then scrape it all into the tin and bake as before. Cool. To assemble, heat the jam in a small pan until runny, then sieve. Barely trim two opposite edges from the almond sponge, then well trim a third edge. Roughly measure the height of the sponge, then cutting from the well-trimmed edge, use a ruler to help you cut 4 slices each the same width as the sponge height. Discard or nibble leftover sponge. Repeat with pink cake. Take 2 x almond slices and 2 x pink slices and trim so they are all the same length. Roll out one marzipan block on a surface lightly dusted with icing sugar to just over 20cm wide, then keep rolling lengthways until the marzipan is roughly 0.5cm thick. Brush with apricot jam, then lay a pink and an almond slice side by side at one end of the marzipan, brushing jam in between to stick sponges, and leaving 4cm clear marzipan at the end. Brush more jam on top of the sponges, then sandwich remaining 2 slices on top, alternating colours to give a checkerboard effect. Trim the marzipan to the length of the cakes. Carefully lift up the marzipan and smooth over the cake with your hands, but leave a small marzipan fold along the bottom edge before you stick it to the first side. Trim opposite side to match size of fold, then crimp edges using fingers and thumb (or, more simply, press with prongs of fork). If you like, mark the 10 slices using the prongs of a fork. Assemble second Battenberg and keep in an airtight box or well wrapped in cling film for up to 3 days. Can be frozen for up to a month.<br>
</details>
<details>
<summary>random2</summary> 
meal_name: Nutty Chicken Curry<br>
meal_category: Chicken<br>
meal_area: Indian<br>
meal_recipe: Finely slice a quarter of the chilli, then put the rest in a food processor with the ginger, garlic, coriander stalks and one-third of the leaves. Whizz to a rough paste with a splash of water if needed. Heat the oil in a frying pan, then quickly brown the chicken chunks for 1 min. Stir in the paste for another min, then add the peanut butter, stock and yogurt. When the sauce is gently bubbling, cook for 10 mins until the chicken is just cooked through and sauce thickened. Stir in most of the remaining coriander, then scatter the rest on top with the chilli, if using. Eat with rice or mashed sweet potato.<br>
</details>

# 2./getmealrecipebyname/
## Definition:
* Users can get the meal recipe by typing the name of meal. Recipe includes name of meal, meal category, meal area and recipe of meal.
* [TheMealDB API](https://www.themealdb.com/api.php) is used to get data. Then those data stored in our database for further reference.
## Query Parameters:
### name : Put space between words. Some examples:
* spanish
* cake
## Example Usage:
* http://52.15.179.49:8000/apis/getmealrecipebyname?s=spanish
* http://52.15.179.49:8000/apis/getmealrecipebyname?s=cake
## Example Return:
<details>
<summary>Spanish Tortilla</summary> 
meal_name: Spanish Tortilla<br>
meal_category: Vegetarian<br>
meal_area: Spanish<br>
meal_recipe: Put a large non-stick frying pan on a low heat. Cook the onion slowly in the oil and butter until soft but not brown – this should take about 15 mins. Add the potatoes, cover the pan and cook for a further 15-20 mins, stirring occasionally to make sure they fry evenly. When the potatoes are soft and the onion is shiny, crush 2 garlic cloves and stir in, followed by the beaten eggs. Put the lid back on the pan and leave the tortilla to cook gently. After 20 mins, the edges and base should be golden, the top set but the middle still a little wobbly. To turn it over, slide it onto a plate and put another plate on top, turn the whole thing over and slide it back into the pan to finish cooking. Once cooked, transfer to a plate and serve the tortilla warm or cold, scattered with the chopped parsley. To accompany, take slices of warmed baguette, stab all over with a fork and rub with the remaining garlic, pile on grated tomatoes and season with sea salt and a drizzle of olive oil.<br>
</details>
<details>
<summary>cake</summary>
meal_name: Pancakes<br>
meal_category: Dessert<br>
meal_area: American<br>
meal_recipe: Put the flour, eggs, milk, 1 tbsp oil and a pinch of salt into a bowl or large jug, then whisk to a smooth batter. Set aside for 30 mins to rest if you have time, or start cooking straight away. Set a medium frying pan or crêpe pan over a medium heat and carefully wipe it with some oiled kitchen paper. When hot, cook your pancakes for 1 min on each side until golden, keeping them warm in a low oven as you go. Serve with lemon wedges and sugar, or your favourite filling. Once cold, you can layer the pancakes between baking parchment, then wrap in cling film and freeze for up to 2 months.<br><br>
meal_name: Rock Cakes<br>
meal_category: Dessert<br>
meal_area: British<br>
meal_recipe: Preheat oven to 180C/350F/Gas 4 and line a baking tray with baking parchment. Mix the flour, sugar and baking powder in a bowl and rub in the cubed butter until the mixture looks like breadcrumbs, then mix in the dried fruit. In a clean bowl, beat the egg and milk together with the vanilla extract. Add the egg mixture to the dry ingredients and stir with a spoon until the mixture just comes together as a thick, lumpy dough. Add a teaspoon more milk if you really need it to make the mixture stick together. Place golfball-sized spoons of the mixture onto the prepared baking tray. Leave space between them as they will flatten and spread out to double their size during baking. Bake for 15-20 minutes, until golden-brown. Remove from the oven, allow to cool for a couple of minutes then turn them out onto a wire rack to cool.<br><br>
meal_name: Carrot Cake<br>
meal_category: Dessert<br>
meal_area: British<br>
meal_recipe: For the carrot cake, preheat the oven to 160C/325F/Gas 3. Grease and line a 26cm/10in springform cake tin. Mix all of the ingredients for the carrot cake, except the carrots and walnuts, together in a bowl until well combined. Stir in the carrots and walnuts. Spoon the mixture into the cake tin and bake for 1 hour 15 minutes, or until a skewer inserted into the middle comes out clean. Remove the cake from the oven and set aside to cool for 10 minutes, then carefully remove the cake from the tin and set aside to cool completely on a cooling rack. Meanwhile, for the icing, beat the cream cheese, caster sugar and butter together in a bowl until fluffy. Spread the icing over the top of the cake with a palette knife.<br><br>
...
</details>

# 3./registeruser/
## Definition:
* This API is responsible for saving required data fields of user to the database. User data that includes name, username, email, and password is saved into database after retrieved by http POST/GET request which is done with the help of the user interface.  
 
## Parameters:
### name : Name of the user
### username : username chosen by the user
### email : email of the user
### password : password of the user
## Api URI:
* http://52.15.179.49:8000/apis/registeruser
## Example Usage:
* Users should fill the form in http://52.15.179.49:8000/registeruser and click to register user button which will make a http post request to the api in order to save the data filled in the form into database.

 <img width="401" alt="Screen Shot 2021-06-10 at 20 26 57" src="https://user-images.githubusercontent.com/47556889/121801189-bd3f1a00-cc3e-11eb-8f54-539a253f3e07.png">




 <img width="117" alt="Screen Shot 2021-06-13 at 12 03 05" src="https://user-images.githubusercontent.com/47556889/121801313-6c7bf100-cc3f-11eb-986d-cd15dc46a4d2.png">

## Example Return:
* User registered

# 4./searchuser/
## Definition:
* This API is responsible for searching for the user with the specified username and if any match found it will return all the available information about this user except password from the database. If there is no matching for specified username it will return a message indicating there is no matching.  

## Parameters:
### user_name : username chosen by the user
## Example Usage:
* http://52.15.179.49:8000/apis/searchuser?user_name=Mustafa
* http://52.15.179.49:8000/apis/searchuser?user_name=a

<img width="260" alt="Screen Shot 2021-06-10 at 20 27 08" src="https://user-images.githubusercontent.com/47556889/121811089-e2964d00-cc6b-11eb-9717-b2f876bca0cd.png">

## Example Return:
* [{"Name": "mustafa", "Username": "Mustafa", "Active User": true, "Email": "mustafa@mail.com"}]
* User matching query does not exist.

# 5./create-event/
## Definition: 
* This API is responsible for saving details of created events in the database. Since this project is not final version of the app, I kept the event attributes simple. In order to create event, event title, event description and city that event is going to take place. After someone enters that fields, with POST request, the event is saved into database.  
## Parameters:
### Title : Title of the event
### Description : Description of the event
### City name : Name of the city that event is going to take place
## Api URI:
* http://52.15.179.49:8000/apis/create-event
## Example Usage:
* Users should fill the form in [Create Event Page](http://52.15.179.49:8000/apis/create-event) and click Save which will make a post request to the api in order to save the data filled in the form into database.
## Example Return:
* Your last event created successfully with given parameters displayed on the same page.
## Weather Forecast API
* When form in the [Create Event Page](http://52.15.179.49:8000/apis/create-event) is filled, the event city field is used to provide a weather forecast to user. I implemented this to inform user about what kind of a weather he/she should expect in his/her city.
* I used [OpenWeather API](https://openweathermap.org/api) to get weather forecast for the city which is given in the [Create Event Page](http://52.15.179.49:8000/apis/create-event). After the event fields are filled and clicked on the Save button,in the back-end, I use that city to use it with GET request to get a dictionary with 'json' format in the python and extract the necessary weather forecast. And after that, along with the 'Your last event created successfully' response, weather forecast is returned in bottom most part of the same page.

# 6./getflag/

## Definition
This is a web API that returns the flag of a country given as an image (64x64).

## Parameters
* country: corresponds to a country code which is tr for Turkey, us for United States.

## API Url
* http://52.15.179.49:8000/apis/getflag?country=tr
* http://52.15.179.49:8000/apis/getflag?country=us

## Example Usage
You should fill the text area at the most bottom of the page http://52.15.179.49:8000/ which in the select your country section. Then please click submit button next to it. Here is the result!

![image](https://user-images.githubusercontent.com/37745467/121800196-11470000-cc39-11eb-998c-ad5355b70a7c.png)

![image](https://user-images.githubusercontent.com/37745467/121800216-33d91900-cc39-11eb-85d4-61ae7bec4364.png)

## Return Object
* Returns an image of a flag as in base64 HTML image form. 

# 7./getcurrencies/

## Definition
This API helps to convert currency units from one to another. It's very simple to use. Just go to the API URL and get the result in json format.

## Parameters
* from: from which currency you want to convert. (Example: TRY EUR USD)
* to: to which currency you want to convert.

## API Url
http://52.15.179.49:8000/apis/getcurrencies?from=TRY&to=EUR

## Example Usage
You should go to the Economy community. There will be a form which is for exchanging currencies. You can fill the text areas as specified in the Parameters section. Then click submit button. Here is the result!

![image](https://user-images.githubusercontent.com/37745467/121800394-27a18b80-cc3a-11eb-93b4-922c798518bf.png)

![image](https://user-images.githubusercontent.com/37745467/121800400-31c38a00-cc3a-11eb-80c2-87d6d805d35d.png)

## Return Object
Json object which contains one attribute.
#### Example Returns
* {"TRY_USD":0.119235}
* {"TRY_EUR":0.098468}

# 8./getquote/

## Definition
* This API receives the first and last names of a famous person as input and returns the quotes registered to this person.
* [quotable API](https://github.com/lukePeavey/quotable) is used to get the data. The quotes are returned from this database.

## Parameters
* first_name: first name of the person. (e.g.: abraham)
* last_name: last name of the person. (e.g.: Lincoln)

## API Url
http://52.15.179.49:8000/apis/getquote?first_name=abraham&last_name=Lincoln

## Example Usage
You will see two fields reserved for input, namely first name and last name. Once you enter those fields and the entered first and last name combination corresponds to a person whose quotes have been registered to the database, then the output displays the quotes of this person.

![image](https://user-images.githubusercontent.com/56365256/121805357-a8b94c80-cc53-11eb-907c-12f8571164c5.png)

![image](https://user-images.githubusercontent.com/56365256/121805400-cd152900-cc53-11eb-9b5d-7f44141d95c7.png)

## Return Object
Json object that contains the number of quotes for this person per page and in total, current page and number of pages, index of last item which is null by default and lastly the results, which contains the tags, id, content, author and the length in characters of the quote.
#### An Example Return
* {"count":15,"totalCount":15,"page":1,"totalPages":1,"lastItemIndex":null,"results":[{"tags":["famous-quotes","wisdom"],"_id":"2C-BAEVx44Os","content":"I walk slowly, but I never walk backward.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":41},{"tags":["famous-quotes"],"_id":"2cApxEvjmdRN","content":"Truth is generally the best vindication against slander.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":56},{"tags":["famous-quotes","history","politics"],"_id":"8KhiOIoj_W","content":"A house divided against itself cannot stand.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":44},{"tags":["famous-quotes","wisdom"],"_id":"9QIEsBMqVJOt","content":"Character is like a tree and reputation like a shadow. The shadow is what we think of it; the tree is the real thing.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":117},{"tags":["famous-quotes","history","politics","friendship"],"_id":"Ckh_FdZYHyf","content":"I destroy my enemies when I make them my friends.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":49},{"tags":["famous-quotes","wisdom"],"_id":"DmBSFmjwZukB","content":"Give me six hours to chop down a tree and I will spend the first four sharpening the axe.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":89},{"tags":["famous-quotes","wisdom","inspirational"],"_id":"HQbv3qLFz1cL","content":"Always bear in mind that your own resolution to succeed is more important than any one thing.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":93},{"tags":["famous-quotes","wisdom"],"_id":"YgSlmT0zyMwE","content":"When you have got an elephant by the hind legs and he is trying to run away, it's best to let him run.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":102},{"tags":["famous-quotes","inspirational"],"_id":"c1krnKmkNc","author":"Abraham Lincoln","content":"I'll prepare and some day my chance will come.","authorSlug":"abraham-lincoln","length":46},{"tags":["famous-quotes","life","wisdom"],"_id":"f1aZRYvKb7Ga","content":"You have to do your own growing no matter how tall your grandfather was.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":72},{"tags":["famous-quotes","life","wisdom","happiness"],"_id":"fZA1DYvIimJ_","content":"Most people are about as happy as they make up their minds to be","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":64},{"tags":["famous-quotes","wisdom"],"_id":"jGNbZBKJFhRZ","content":"Be sure you put your feet in the right place, then stand firm.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":62},{"tags":["famous-quotes","inspirational"],"_id":"x8zoyRtfIPRg","content":"I will prepare and some day my chance will come.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":48},{"tags":["famous-quotes"],"_id":"x9kAYDPv-Rz","content":"Important principles may, and must, be inflexible.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":50},{"tags":["famous-quotes","life"],"_id":"zOivJtHmwWgt","content":"The best thing about the future is that it only comes one day at a time.","author":"Abraham Lincoln","authorSlug":"abraham-lincoln","length":72}]}

# 9./finddistance/
## Definition:
* This is API finds the distance between two given addresses. 
 
## Parameters:
* country_from : country of the user 
* city_from : city of the user
* county_from : county of the user
* country_to : country of the event took place
* city_to : city of the event
* county_to : county of the event

## Api URI:
* http://52.15.179.49:8000/apis/finddistance 

## Example Usage:
* Users can be fill the form in http://52.15.179.49:8000/distance and submit to use API or they can use it directly from API URI with parameters.
* ![input](https://github.com/bounswe/2021SpringGroup8/blob/master/Imgs/distance.png?raw=true)
* http://52.15.179.49:8000/apis/finddistance?country_from=turkey&city_from=ankara&county_from=yenimahalle&country_to=turkey&city_to=istanbul&county_to=besiktas
#### Example Returns
331.2783855346241