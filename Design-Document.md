## Project Title
TuffyFood
## Authors:
1. Justin Lieng (jlieng@csu.fullerton.edu)
2. Nicholas Chung (minsuhk@csu.fullerton.edu)
3. Daniel Truong (anhduy1202@csu.fuillerton.edu)

## Background and motivation
There are constantly new students at Cal State Fullerton, whether it's first years or transfers. We want to provide a tool that can be utilized by not only those new students but all students of Cal State Fullerton in order to help them discover their food options and also provide feedback on them.

### Summary
In our app, students can discover the food options of Cal State Fullerton and leave reviews which can be anonymous. Our app is useful for those who need more information on food places.

Feature 1: Restaurant Options (Daniel Truong) - Displays the restaurant options of CSUF with a picture and name of the place.

Feature 2: Login/Registration (Daniel Truong) - Authorize user through email and display prompt for user to sign up if they haven't logged in

Feature 3: Reviews (Justin Lieng) - Members of the app will be able to write reviews for the food places of CSUF.

Feature 4: Profile Page (Justin Lieng) - Displays information about the user such as name, year, email, and number of reviews

Feature 5: Favorites Page (Justin Lieng) - Displays the user's favorites restaurants. The user can add or remove restaurants in their favorites list.

Feature 6: Search Bar (Nicholas Chung) - Searches with exact names using the search bar button.

Feature 7: Restaurant Details + Reviews (Daniel Truong) - Users be able to see the restaurant reviews and see more information about it

Feature 8: Map (Justin Lieng) - Displays a map of the campus that is color coded with the locations of the restaurants on campus.

## Progress
### Check-in 1
#### Justin Lieng:
I added a new file to the repository: reviewClass.swift. This file contains a class for the reviews which has the properties and methods necessary for a functioning review feature. One problem I encountered was whether to implement an anonymous feature because my group and I weren't sure yet if we wanted that feature. Deciding this would be based on if we wanted a log in feature for our app. We ultimately came to a consensus and did not implement the anonymous feature.

#### Todo list:
1. I plan on completing the unit tests for the feature that I worked on, which is reviews.

#### Daniel Truong:
Adding Cocoapods and Firebase Auth dependencies, creating multiple screen for multi-screen navigation, refactor code files structure and architecture in MVC 

#### Todo list:
1. Describe what you plan to accomplish by the next code checkin. You can check the milestone list for reference.

#### Nicholas Chung:
I added in the restaurantClass and restaurantObjects files. Class file sets up the usage of the objects file.

#### Todo list:
1. Make unit tests to make sure that the getter functions in the class file work properly.

### Check-in 2
#### Justin Lieng:
I completed writing the unit tests for the review class. Contrary to check-in 1, we decided to implement an anonymous feature so I edited the reviewClass.swift file and added that.

#### Todo list:
1. In the next check-in I hope to create more classes as needed and try to use the review class inside the screen view.

#### Daniel Truong:
Finished Login / Register screen as well as set up segue between Login / Register screen to Home Screen

#### Todo list:
1. Created Home Screen to display food places

#### Nicholas Chung:
I created unit tests and I modified the restaurantClass file a bit to make it work with the unit tests.

#### Todo list:
1. Create a way to read restaurant information from Firebase database.

### Check-in 3

#### Developer 1 name: Justin Lieng
I worked on creating a tab bar navigation that appears after logging into the app. The tab bar consists of three tabs: Home,Profile, and Favorites. With this feature, users will be able to navigate to different areas of the app that they can use. I did this by creating a segue from the login/register page directly to the tab bar navigation itself in order for it to appear. The tab bar navigation will automatically show the Home tab.

#### Todo list:
1. I plan to further develop the tab bar navigation by filling the contents of the Profile and Favorites tab page. The Home tab page already has content. I also want to add more details into my reviewClass.swift file as needed and clean that up.

#### Daniel Truong
Fetched the food places data from Firebase and use TableViewUI to display those food places in Home Screen 

#### Todo list:
1. Create the Food places details, reviews + Submit Reviews functionality

#### Developer 3 name: Nicholas Chung
Created a test array and have it display data on a different storyboard. 

#### Todo list:
1. Try to create a search bar that can work with an array. 
2. Try to have function that produces the table work when the arrary is located in a different file. 

### Check-in 4

### Developer 1 name: Justin Lieng
Displayed the user's favorites on the favorites page.

### Todo list:
1. I plan to touch up the displaying of the user's favorites to look like what it does on the Home Screen.
2. Try to make the information on the profile page unique to each user.

#### Daniel Truong
Food places detail screen 

#### Todo list:
1. Display the reviews on the detail screen
2. Fine-tuning to detail screen

#### Developer 3 name: Nicholas Chung
Allowed information of array to be usable in one file even though array itself is in another file.

#### Todo list:
1. Try to create a search bar that can work with an array. 

### Check-in 5

### Developer 1 name: Justin Lieng
Finished up the favorites page by completing the feature of displaying the user's favorite restaurants. This feature is directly connected to the newly added star button next to each restaurant on the home page. Finished up the profile page. 

## Todo: Create the map for CSUF Food places:
* Create a new View Controller 
* Connect that View Controller to be a tab bar item
* Drag an UIImage View to display the map
* Connect the UIImage to be an IBOutlet
* use the code in PlaceDetailVC to load the image (line 127, line 144)

#### Daniel Truong
Fixing login bug ( it logged you in despite you entered the password, user email wrong ), now it should prevent you from logging in for invalid credentials

Complete reviews form UI and posting reviews to Firebase

#### Developer 3 name: Nicholas Chung
Created the search bar function to allow the search bar button to work with exact searches.

### Final Changes

### Justin Lieng
Added a map feature which can be accessed on the last tab bar icon. This displays the map of the campus which is color coded with the restaurants. Added unit tests for the review class.

### Nicholas Chung
Added back the units tests for the restaurant class. 

## Design
![image](https://user-images.githubusercontent.com/58461444/155461841-b89ac261-367f-47ef-8d30-acea7b680441.png)