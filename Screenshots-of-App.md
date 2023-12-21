# Pictures
## Signup screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/signup_buzzcut.png" width=25%>

## Signin screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/signin_buzzcut.png" width=25%>

### Code for signup/signin screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/signupin_code_buzzcut.png" width=80%>

#### Description of advanced blocks

- When screen is opened:
  - Program checks to see if the user has saved username and password
  - If yes, the credentials are put into the proper textboxes
- Google firebase api
  - For the sign up function the firebase api takes the username and password inputs and puts them into their servers then asks the user to begin the verification process
  - For the sign in function the firebase api attempts to match what it has on its servers
    - Once matched the app will take you to your profile screen if user is a returning profile
    - If user has no profile, the function will direct the new user to the profile setup screen

## Profile setup screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/profilesetup_buzzcut.png" width=25%>

### Code for setup screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/profilesetup_code_buzzcut.png" width=100%>

#### Description of advanced blocks

- Upload buttons
  - These are the buttons pressed to upload to the real-time database
  - Puts whatever is in the textbox into the proper place in the user section of the RTDB
- Addpic button
  - Uses the camera app feature to set the profile picture
  - Uploads photo url to RTDB under user section
- Barber checkbox
  - If toggled on, will make certain optional inputs visible:
    1. Barbershop name
    2. Barbershop location
- Submit button
  - This button checks to see if each Boolean set is true
  - If all Booleans are true, the user can navigate to the profile screen

## Userfeed screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/userfeedscreen_buzzcut.jpg" width=25%>

### Code for userfeed screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/userfeedscreen_code_buzzcut.png" width=80%>

#### Description of advanced blocks

- When the screen is opened:
  - All rows are deleted from the data table feed_displays, which stores information for all posts in the database
  - If there are posts, then get all posts from the "posts" top-level object in the database. Each post is the unique ID of the post, created when posting
  - Loop through these posts and insert the image_url, description, and the post ID into the feed_displays table, which the data viewer grid can then read from

- When an item in the data viewer grid is clicked:
  - Get the post ID from the feed_displays table, and use it to get the post ID and the user ID that created the post
  - Set those values into the selected_post_id and the selected_user_id
  - Set the exit variable to the current page (allows for back travel in navigation windows)
  - Navigate to the User Feed Picture Extension screen, with the selected_post_id and selected_user_id as variables to show information on that screen

## Profile screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/profilescreen_buzzcut.jpg" width=25%>

### Code for profile screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/profilescreen_code_buzzcut.png" width=100%>

#### Description of advanced blocks

- When the screen is opened:
  - Check if the user is a barber or not
  - If they are, make the barber icon, barber name, and barber location true
  - Set display name, profile picture, description label, barber name, and barber address all from reading the firebase based on the user ID
  - Delete all the rows in the table to make sure it is cleared
  - If the user has posts in the Firebase, make a list of all the posts separated by ,
  - Fill table 1 with the posts and descriptions
  - Table 1 fills the data viewer grid

- When an item in the data viewer grid is clicked:
  - Set the variables selected post and selected user ID
  - Set exit variable so the x button navigates you back to your profile
  - Navigate to the User Feed Picture Extension
- This is the first screen (other than the setup screen) the user sees when they enter the app
  - On the top left there is the Nav bar button, this will take the user to different screens such as:
    - User Feed
    - Camera
    - Map
    - Settings
### Code for profile screen extension

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/profilescreenext_code_buzzcut.png" width=100%>

#### Description of advanced blocks

- When screen is opened:
  - Program checks to see if user has filled out barber details
    - If items are null, barber details are not shown
    - If items are not null, the details will be set visible directly under the user details
  - The cloud variables in the user section of the RTDB listed below will be displayed:
    - displayname
    - profileimage
    - description
    - barbershopName
    - barbershopLocation
  - The program then checks to see if the posts list in the user section of the RTDB is not null
    - If available, it will parse the list for post IDs and display them in the post display
- When item from dataviewer grid is selected
  - Sets selected post ID variable to selected image
  - Sets selected user ID from getting the post ID and works back into the RTDB
  - Exit button variable is set to "Profile" screen
  - Program navigates to the User Feed Picture Extension screen
- Post button
  - Navigates to camera screen for quick access
- Profile extension
  - Includes same functionality with some exceptions:
    - The user ID is the selected user ID from the feed
    - Using the selected user ID, the program grabs all details required 
    - No post button included

## Camera screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/camerascreen_buzzcut.jpg" width=25%>

### Code for camera screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/camerascreen_code_buzzcut.png" width=100%>

#### Description of Advanced blocks

- Capture button
  - Uses camera app functionality
  - Takes photograph with device camera
  - Sets the variable img_URL to the proper URL
  - Displays the image taken on the app
- Upload from library button
  - Uses file access functionality
  - Sets the variable img_URL to the proper URL
  - Displays image
- Final upload button
  - Calls Post_ID_creation API
    - This generates a unique string hash value to upload with the post
    - API is used for the picture extension screen functionality
  - Sets the post_ID variable to the value from the API
  - Sets the post description in the Google Firebase API
  - The program checks to see if the user has any posts in the RTDB user section
    - If their profile has posts, the post ID will join with the already made string
    - If their profile has no posts, the post ID will fill in the empty section
  - User is navigated to the profile screen to see their new post


## Picture extension screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/pictureextension_buzzcut.jpg" width=25%>

### Code for picture exension screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/userfeedpicextension_code_buzzcut.png" width=100%>

#### Description of advanced blocks

- When screen is opened
  - The program checks if the barber credentials are not null
    - If not null, the barber icon is visible
  - The program checks if the stored variable userID is the same as the selected ID
    - If they are the same, the post delete button will be placed at the bottom of the screen
  - The cloud variables in the user and posts section of the RTDB listed below will be displayed:
    - Variables from selected_user_id
      - Profileimage
      - Displayname
    - Variables from selected_post_id
      - Image
      - Description
- Post Delete button
  - This is only available if the user ID matches the selected user ID variable
  - Program creates list of posts from posts section under the users part of the RTDB
  - This button will append the postID from the posts list in the users part of the RTDB
  - If the list is empty
    - Program sets the posts list to null
  - If the list isn't empty after postID deletion
    - The posts list updates in the RTDB
  - Program sets the selected post ID variable to null and navigates to the exit variable screen

## Map screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/mapscreen_buzzcut.jpg" width=25%>

### Code for map screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/mapscreen_code_buzzcut.png" width=100%>

#### Description of advanced blocks

- Search selected area
  - Uses the built in location sensor blocks with added functionality according to the Google Maps API
    - places variable is hard coded to search for "haircut OR stylist OR barber", which searches using Google Maps search queries
    - The radius is also hardcoded, and does not seem to be entirely functional
    - The latitude and longitude are selected as the current location of the map's focus. This can change by clicking and dragging the map
    - The page token is unused and the language is English
    - This returns the results, which is a formatted list of JSON object that can be read
  - The error messages are self explanatory
  - call deleteAllMarkers removes current markers (if any) from the current map
  - Calling add markers to map, which will be described after
- Search near me
  - Uses the built in location sensor blocks
    - Uses the sensors to get your location and returns the latitude and longitude of your location (other values are unused)
  - Uses the built in location sensor blocks with added functionality according to the Google Maps API
    - places variable is hard coded to search for "haircut OR stylist OR barber", which searches using Google Maps search queries
    - The radius is also hardcoded, and does not seem to be entirely functional
    - The latitude and longitude are selected as your current location, which was retrieved in the previous function
    - The page token is unused and the language is English
    - This returns the results, which is a formatted list of JSON object that can be read
  - The error messages are self explanatory
  - call deleteAllMarkers removes current markers (if any) from the current map
  - Calling add markers to map, which will be described after
  - The embedded map is then set to focus on your location
- add markers to map
  - This function loops through the results (list of formatted JSON objects)
  - From that JSON object, it calls the addMarker function from the maps embed (this adds a colored marker to show information on a specific location)
    - This function takes in latitude, longitude, the title of the location, a description, and the pinColor (hardcoded to be red). All other values are taken from the formatted JSON object, which contains all of the information from a Google Maps Places API call. We use the name of the location, the description is a string containing the address, rating, and the latitude and longitude 
    - This then adds a marker for each JSON object, showing all relevant local shops with their address, name, and rating to view
  - Then the markers are visible on the map in the locations they were pulled from

## Settings screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/settings_buzzcut.jpg" width=25%>

### Code for settings screen

<img src="https://github.com/daxtontassone/BUZZCUT305/blob/main/docs/settings_code_buzzcut.png" width=100%>

#### Description of advanced blocks

- Upload buttons
  - Updates the RTDB values for the following:
    - displayname
    - description
    - profileimage
- Signout button
  - Uses Google Firebase API to sign out
  - Navigates user to sign up/in screen
- Reset password button
  - Uses Google Firebase API to sent an email to the user
- DELETE button
  - The changes made during this process are final
  - Nullifies any detail in the RTDB that has the user's userID attached to it
  - Will require the user to sign in again after pressing the confirmation button