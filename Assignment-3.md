# **Objective**
* To develop an application for displaying YouTube videos based on the keywords entered by the user by using YouTube data API
* To develop an application to retrieve the twitter friends ids list using the Twitter API and visualizing the result using d3.js
## **YouTube API:**
### _Features and execution steps:_
* This is the home page where the user can enter his keywords and click on search to display the results

* Once the keyword like ‘travel’ is given in the keyword search bar, we get the youtube videos title and the relevant videos are displayed using iframe

* Videos are also displayed when a group of keywords are given as a string like ‘kansas city best tourist attractions’

Snippet:


## **Twitter API: **
### **Features and execution steps:**
* Twitter developer account is created for obtaining the API Key, callback and authentication tokens

* For the social login connection, I’ve used Auth0.com for obtaining the consumer key and consumer secret.


* On clicking the authorize button results are displayed in tree format

* The resultant json is visualized using the d3.js as a tree to implement zoom in and zoom out

* Zoom in and Zoom out functionality is also done using d3.js
