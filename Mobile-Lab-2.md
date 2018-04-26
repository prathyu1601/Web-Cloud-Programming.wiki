## **OBJECTIVE:**

To develop Android mobile applications given below:

## **Part – I:** Step Counter
To complete the Step Counter pedometer application with the given TODO instructions and to create the activity_main.xml to have a simple UI displaying the Number of Steps, Start and Stop button.

## **Part – II:** Google Mobile Vision API for Face detection with landmarks
To develop an android mobile app which recognizes the Facial features landmarks like eyes, smile, nose etc. and then process the given input image and finding the probabilities of Smile and status of the left eye and right eye.

## **FEATURES & STEPS OF EXECUTION:**

### Part – I: Step Counter
* Step Counter mobile application counts the Number of Steps as we walk, run or motion of our device. This counting of the steps is done by using Accelerometer sensor in the device.

* The values from Accelerometer are passed to SensorFilter.java to filter out values. And the results are shown to user using MainActivity.java

* activity_main.xml is displayed with UI as below with two buttons i.e, START PEDOMETER and STOP PEDOMETER and a text view for displaying Number of Steps: in relative layout.

![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Mobile%20Lab2/Documentation/Images/Screenshot_20170108-093154.jpg)

* When the START PEDOMETER button is clicked, app will start recording the count of the steps based on motion and “Number of Steps:” are displayed to the user.

* Similarly, when STOP PEDOMETER button is clicked the count increment is stopped irrespective of motion.

![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Mobile%20Lab2/Documentation/Images/Screenshot_20170108-114914.jpg)

### _Code Snippet:_

* By writing below code in MainActivity.java according to the given TODO instructions, the result in shown in activity_main.xml file. Firstly we create the instances of Sensor Manager and StepDetector and registering it on btn_start and unregistering it on btn_stop and assign variables to the views in xml.

![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Mobile%20Lab2/Documentation/Images/MobileLab2-3.JPG)

### Part – II: Google Mobile Vision API for Face detection with landmarks

* This mobile app detects the facial feature landmarks like eyes, nose and mouth etc., and status of left eye, right eye and smile probability for a given input image. In this app I’ve used Google Mobile Vision face detect API in photos for classification. There by we get Smile probability, whether the person in the image Right Eye, Left Eye are open or closed and Smiling or not by getting the probabilities.

![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Mobile%20Lab2/Documentation/Images/part2.JPG)



