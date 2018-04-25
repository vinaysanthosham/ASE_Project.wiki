                                Welcome to ASE Project Increment 3 WIKI Page!!


Team Members: 

              Vineeth Reddy Kottam - 15,

              Naga Sirisha Sunkara - 40,

              Vinay Santhosham     - 32,

              Venkata Bhavesh Polareddy - 28
  
LabId: 7

Professor: Yug Yung Lee

## Increment 3:


## Overall Goal:

Many People face a tough task in reading the content on the medicine, to know its side issues, other realted information about the drug such as dosage. Our application resolves this tasks and make the work easier. This Application will guide the user by showing the side issues of the drug and other information related to the medicine and also displays the nearby pharmacy stores.

## Significance:

As we can find many applications related to smart health, our application standsout among those other apps. Our application’s significance is to take the information  on the drug and convert to text and displays its side issues and warnings on it and drug related information. User can also view the closest Medical stores.

## Objectives:

In this application, the main objective is to show the drug side issues and make users to see the information drug easily and also finding the nearby medical stores from the users current location. 

## System Features:

1)	Login Page for User to login into the Application.
2)	Registration page where user gets access to login into the application.
3)	Getting the current location by taking  latitude and longitude using Geolocation plugin.
4)	Getting the location of the nearby pharmacy stores using FourSquare API. Moreover, it will display the store’s location on google maps with the help of Google Maps API.
5)	Giving access to the user to take image of the drug using camera plugin and display the text and information on the drug.
6)	Text detection (i.e., name and information of the drug) from the image using Cloud Vision API from Google and it will use one drug database api to find the side effects of the drug and warn the user.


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