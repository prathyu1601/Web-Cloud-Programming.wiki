# **Objective**
* To develop an application for displaying YouTube videos based on the keywords entered by the user by using YouTube data API
* To develop an application to retrieve the twitter friends ids list using the Twitter API and visualizing the result using d3.js
## **YouTube API:**
### _Features and execution steps:_
* This is the home page where the user can enter his keywords and click on search to display the results
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/youtube1.JPG)
* Once the keyword like ‘travel’ is given in the keyword search bar, we get the youtube videos title and the relevant videos are displayed using iframe
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/youtube2.JPG)
* Videos are also displayed when a group of keywords are given as a string like ‘kansas city best tourist attractions’
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/youtube3.JPG)
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/youtube4.JPG)
Snippet:
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/youtube5.JPG)
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/youtube7.JPG)
## **Twitter API:**
### _Features and execution steps:_
* Twitter developer account is created for obtaining the API Key, callback and authentication tokens
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/twitter2.JPG)
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/twitter3.JPG)
* For the social login connection, I’ve used Auth0.com for obtaining the consumer key and consumer secret.
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/twitter5.JPG)
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/twitter1.JPG)
* On clicking the authorize button results are displayed in tree format
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/twitter8.JPG)
* The resultant json is visualized using the d3.js as a tree to implement zoom in and zoom out
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/twitter7.JPG)
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/twitter1.JPG)
* Zoom in and Zoom out functionality is also done using d3.js
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/zoomout.JPG)
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Assignment-3/Documentation/Images/twitter6.JPG)