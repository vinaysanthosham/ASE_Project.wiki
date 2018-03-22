                                Welcome to ASE Project Increment 2 WIKI Page!!


Team Members: 

              Vineeth Reddy Kottam - 15,

              Naga Sirisha Sunkara - 40,

              Vinay Santhosham     - 32,

              Venkata Bhavesh Polareddy - 28
  
Class Id: 15,40,32,28

LabId: 7

Professor: Yug Yung Lee

## Increment 2:


In this increment we have implemented Google Cloud Vision API and added Geo location Plugin to notify the nearest pharmacy stores in Google Maps. And also made UI changes.

## Overall Goal:

In the present scenario. People are very busy with their day to day tasks.
They don’t have enough time to consult doctor. Our application makes
their tasks simple and easier. It will assist the user in the following was, it
will display the nearest pharmacy stores based on the current location, it
will display the adverse affects of the drug and etc.

## Significance:

Today we can see a bundle of applications for medical assistance, but our
application stands out among all. In this application user enters symptoms
that he senses and will acquire the diseases which are connected with the
symptoms he entered. And also user is assisted with the nearest
pharmacy location and the Doctor available nearby.

## Objectives:

The main objective of developing this project is to make user’s work
simple and easy. The tasks to be performed in this application are the user
can get the details of the disease based on the symptoms entered. He can
get see the categeory of the disease and he can find specialist for that
disease. He can choose an option to find the nearest medical stored based
on the current location.

## System Features:

1. Login Page for User.
1. Register page for User where he can create a account to get access for the application.
1. First it will detect the user location later it will display the nearest pharmacy locations. Finally, it will display the store location on google maps using Google Maps API.
1. It will detect the text (i.e., name of the drug) from the image and it will use one drug detection API and it will find the side effects of the drug and warn the user.

## Existing Services/REST API

**FourSquare API:**

This API is used to get nearest pharmacy stores when location is given as
input for the application.

**Ionic Framework:**

This framework is used mainly because to run the application in all types
of devices i.e in Web, Android and IOS.

**Google Maps API:**

It will locate the pharmacy stores based on the currect location and show
map markers on google maps.

**Google Cloud Vision API:**

We use this API for text detection. It will detect the text from the image
and it will display on the screen.

**API’s To Be Used:**

1. apiMedic- The api used to get issues or diseases based on the
symptoms specied by the user
1. Vuforia- This API is used for presenting AR in our application. It
should show the adverse the drug affects on the tablets.

## Implementation and Deployment:

We developed our application using Google cloud vision API, Google
Maps API and FourSquare API’s. Process flow of our application is
mentioned as steps in the below screen shots.

**Login Page:**

**1.Login page**

design and user input fields are mentioned here for the
application.

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/login.PNG)

**2. On unsuccessful login:**

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/loginunsucc.PNG)

**Registration:**

Before logging in, any user he should register to get account access.
Register page contains different fields to enter such as Username,
Firstname, Lastname, Password and Confirm Password with validations
for password.

**1. Register**

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/register.PNG)

**2. On successful register:**

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/regsuccess.PNG)

**3. On Entering Invalid Credentials:**

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/regisunsuccess.PNG)

## Home Page:

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/home.PNG)

In the home page we have implemented two functionalities.

**1. Get nearest pharmacy locations**

In this we are getting locations of nearest pharmacy stores
based on the device location. It will display the map
markers on google maps.

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/nearestpharmacy.PNG)

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/mapmarkers.PNG)

**2. Drug side effects**

Here the user will take the picture of the drug and we will
detect the text from the image and we will use the drug
API to find the side effects of the drugs. For now we had
done the text detection part the rest will be implemented in
next increment.

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/textdetection.PNG)

![](https://github.com/vinaysanthosham/ASE_Project/blob/master/ASE%20Project/Documentation/textdetectionoutput.PNG)

## Project Management

### 1. Completed Tasks
The following tasks are completed in increment-2,
1. Completed designing Login and Register Pages
1. Validating the user based on credentials
1. Displaying the nearby pharmacy stores in particular location using FourSquare API
1. Displaying the map markers on the maps using google Maps API
1. Detecting text from the image using Google Cloud Vision API

### 2. Work to be Completed
Tasks to be completed are,
1. Adding Layouts for other pages
1. Completing other pages by using ApiMedic API
1. Integrating Augmented reality
1. Displaying drug side effects

## References

1. https://foursquare.com/
2. http://apimedic.com/
3. https://creately.com/app/
4. https://cloud.google.com/vision/
5. https://www.sitepoint.com/image-recognition-with-the-google-vision-api-and- ionic/