* [Team Details](#Team-Details)
* [Objectives](#Objectives)
* [Features](#Features)
* [Steps](#Steps)
* [Youtube Video](#Youtube-Video)
* [Configuration](#Configuration)
* [Limitations](#Limitations)
* [References](#References)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Jonathan Wolfe</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>28</td>
    </tr>
    <tr>
        <td>Bill Yerkes</td>
        <td>wy2n6@mail.umkc.edu</td>
        <td>BillYerkes</td>
        <td>31</td>
    </tr>
</table>

# Objectives
This lab is divided into two parts. The first part involves the creation of login and registration pages. The registration and login data should be stored in the local storage. The user must login to access the main page. The second part involves creating a main page prompting the user for a food item, utilizing a text-to-speech(TTS) API to say the name of food item then querying a food database API for the nutritional information and displaying the description of the food item, the amount of calories in a serving of that item and the weight of a serving. The APIs, "api.nutritionix.com" and "responsivevoice.org/api/", were used to provide nutritional info and TTS functionality, respectively.

# Features
* Single user login
* Single user registration to save first and last name, username and password used to login
* Prompt for food item
* Submit food item to receive nutritional info about the food item 
* TTS for entered food item when the item is submitted
* Returns the amount of calories per serving and weight of a serving for the food item

# Steps
## App Files

### Index.html
This is the entry point HTML file. The app component is injected where the line <app> occurs.

### app.module.ts
This file is responsible for routing/controlling all of the different components, libraries and other files together into a functional application.

### app.routing.ts
### app.component.html
### app.component.ts
### authentication.service.ts
### user.service.ts
### auth.guard.ts
### fake-backend.ts
### jwt.interceptor.ts
### error.interceptor.ts

## Login Page
This component was adapted from [Angular 7 - User Registration and Login Example & Tutorial](https://jasonwatmore.com/post/2018/10/29/angular-7-user-registration-and-login-example-tutorial).

![Login Page](https://github.com/BillYerkes/Lab3/blob/master/Documentation/Login%20Page.png)

### login.component.html
### login.component.ts

## Registration Page
This component was adapted from [Angular 7 - User Registration and Login Example & Tutorial](https://jasonwatmore.com/post/2018/10/29/angular-7-user-registration-and-login-example-tutorial).

![Registration Page](https://github.com/BillYerkes/Lab3/blob/master/Documentation/Registration%20Page.png)

### register.component.html
### register.component.ts

## Main Page

![Main Page](https://github.com/BillYerkes/Lab3/blob/master/Documentation/Main%20Page.png)

![Nutritional Info](https://github.com/BillYerkes/Lab3/blob/master/Documentation/Nutritional%20Info.png)

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/IN5SoHabG7M/0.jpg)](https://www.youtube.com/watch?v=IN5SoHabG7M)

# Configuration
There are no configurations used in this lab

# Limitations
* Returns the first item found from the nutritional database
* Only stores data in local storage, so logging in on another system is not possible

# References
1. [Angular 7 - User Registration and Login Example & Tutorial](https://jasonwatmore.com/post/2018/10/29/angular-7-user-registration-and-login-example-tutorial)