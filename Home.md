# Step by step tutorial making a CRUD in angular
***
>In this tutorial, I will perform CRUD operations in an angular web application, for the back-end, I will assume that I have an API developed together with its database in ASP.NET and on the front-end I will use angular with the styles of bootstrap.

I am using Visual Studio Code as a tool to build my application.
[Download](https://code.visualstudio.com/)
***
## Step 1. Build UI Application
>Now, we create the Web application in Angular 7 that will consume Web API.
First we have to make sure that we have Angular CLI installed. 
Open command prompt and type below code and press ENTER:

npm install -g @angular/cli -g

Now, open Visual Studio Code and create a project.

Open TERMINAL in Visual Studio Code and type the following syntax to create a new project. We name it contable.

ng new contable

After that, hit ENTER. It will take a while to create the project.

Once created, the project should look like this:

***
Aqui va la imagen
***
## Step 2 create component 
Now I'm going to create a component called user, for that, I enter the project path in the terminal and write the command.

ng g c usuario
***
imagen
***

Next we create a new component with which we perform the user's records
***
imagen
***
As the user registry has a drop-down list then we create a component for gender which will control the list of genres, we create another component to create or add new genres and the service that will allow us to consume the sent data generated from the API.
***
imagen
***
## Step 3 create service 
Now, I will create the service, which establishes the connection to the API through routes and an interface file
***
imagen
***

## Step 4 create interface 
We create an interface which saves the data sent from the API
***
Imagen
***

Now we create the interface that temporarily stores the data of the gender.
***
imagen
***
## Step 5 app.module.ts and app.component.html

Now, we are going to import necessary libraries and to reference the routes of the views in the class app.module.ts, we write the following code.
***
imagen
***
After referencing the routes and importing the libraries we configure the app.component.html file, we write the following code. 
***
imagen
***
>Now, we install and configure the angular.json file, where the next line of code should be entered.
****
imagen
***
