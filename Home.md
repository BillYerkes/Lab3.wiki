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
The following files in this section control the functionality of the application by routing and controlling all the component and interactions between each file.

### Index.html
This is the entry point HTML file. The app component is injected where the line <app> occurs. This is also the point where the required files from external sources are downloaded.

```html
<!DOCTYPE html>
<html>
<head>
    <base href="/" />
    <title>Nutrition App</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <!-- bootstrap css -->
    <link href="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.3.1/css/bootstrap.min.css" rel="stylesheet" />
    <!-- Text-to-Speech js file -->
    <script src="https://code.responsivevoice.org/responsivevoice.js?key=4VtmQIHH"></script>
    <!-- JQuery js file -->
    <script src="https://code.jquery.com/jquery-2.1.4.min.js"></script>
</head>
<body>
    <app>Loading...</app>
</body>
</html>
```

### app.module.ts
This file is responsible for routing/controlling all of the different components, libraries and other files together into a functional application.

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { ReactiveFormsModule } from '@angular/forms';
import { HttpClientModule, HTTP_INTERCEPTORS } from '@angular/common/http';

// used to create fake backend
import { fakeBackendProvider } from './_helpers';

import { appRoutingModule } from './app.routing';
import { JwtInterceptor, ErrorInterceptor } from './_helpers';
import { AppComponent } from './app.component';
import { HomeComponent } from './home';
import { LoginComponent } from './login';
import { RegisterComponent } from './register';

@NgModule({
    imports: [
        BrowserModule,
        ReactiveFormsModule,
        HttpClientModule,
        appRoutingModule
    ],
    declarations: [
        AppComponent,
        HomeComponent,
        LoginComponent,
        RegisterComponent
    ],
    providers: [
        { provide: HTTP_INTERCEPTORS, useClass: JwtInterceptor, multi: true },
        { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true },

        // provider used to create fake backend
        fakeBackendProvider
    ],
    bootstrap: [AppComponent]
})
export class AppModule { };
```

### app.routing.ts
This file holds the routing procedures for routing between each component.

```typescript
import { Routes, RouterModule } from '@angular/router';

import { HomeComponent } from './home';
import { LoginComponent } from './login';
import { RegisterComponent } from './register';
import { AuthGuard } from './_helpers';

const routes: Routes = [
    { path: '', component: HomeComponent, canActivate: [AuthGuard] },
    { path: 'login', component: LoginComponent },
    { path: 'register', component: RegisterComponent },

    // otherwise redirect to home
    { path: '**', redirectTo: '' }
];

export const appRoutingModule = RouterModule.forRoot(routes);
```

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
This page was developed from the APIs api.nutritionix.com and responsivevoice.org. This page provides a means of entering a food item name into a text field and searching the database to see the amount of calories in a serving and the weight of the serving. The name of the food item is also said through a TTS API.

The following code creates the basic web form.
```html
<p>Please enter the name of a food item to retrieve the amount of calories contained in a serving and its weight:</p>
<form [formGroup]="foodForm" (ngSubmit)="onSubmit()">
    <div class="form-group">
        <label for="FoodItem">Food Item</label>
        <input type="text" id="FoodItem" formControlName="FoodItem" class="form-control">
    </div>
    <div class="form-group">
        <button onclick="responsiveVoice.speak($('#FoodItem').val());" class="btn btn-primary">
            Search
        </button>
    </div>
</form>
```

The following displays the nutritional info when it is received.
```html
<div *ngIf="item">
    <p>Food: {{item.name}}</p>
    <p>Calories per serving: {{item.calories}}</p>
    <p>Weight per serving in grams: {{item.weight}}</p>
</div>
```

The following code initializes the web form to get user input and the onSubmit function to handle when a user wants to search for a food item.
```typescript
import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({ templateUrl: 'home.component.html' })
export class HomeComponent implements OnInit {
    foodForm: FormGroup;
    item;

    constructor(
        private http: HttpClient,
        private formBuilder: FormBuilder
    ) { }
    
    ngOnInit() {
        this.foodForm = this.formBuilder.group({
            FoodItem: ['', Validators.required]
        });
    }

    onSubmit() {
        const base = 'https://api.nutritionix.com/v1_1/search/';
        const food = this.foodForm.controls.FoodItem.value + '?results=0:1&fields=*';
        const appID = '&appId=45876827';
        const apiKey = '&appKey=5e64cf8b4630c5929e1c40949be9290e';
        this.http.get(base + food + appID + apiKey)
            .subscribe((data: any) => this.item = {
                name: data.hits[0].fields.item_name,
                calories:  data.hits[0].fields.nf_calories,
                weight: data.hits[0].fields.nf_serving_weight_grams
            });
    }
}
```

The following is the initial main page.
![Main Page](https://github.com/BillYerkes/Lab3/blob/master/Documentation/Main%20Page.png)

The following is the main page with nutritional info of a food item displayed.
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
2. [Nutritionix API](https://developer.nutritionix.com/)
3. [Responsive Voice API](https://responsivevoice.org/api/)