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

![#2_1](https://user-images.githubusercontent.com/31752725/59159739-b1d71800-8a93-11e9-89d2-36627e069a0f.jpg)
***
## Step 2 create component 
Now I'm going to create a component called user, for that, I enter the project path in the terminal and write the command.

ng g c usuario


![component](https://user-images.githubusercontent.com/31752725/59159747-c4e9e800-8a93-11e9-9a3d-3484644cdbec.jpg)
***

Next we create a new component with which we perform the user's records

![component2](https://user-images.githubusercontent.com/31752725/59159748-c5827e80-8a93-11e9-9ecb-14ea5355a251.jpg)
***
As the user registry has a drop-down list then we create a component for gender which will control the list of genres, we create another component to create or add new genres and the service that will allow us to consume the sent data generated from the API.

![component3](https://user-images.githubusercontent.com/31752725/59159749-c5827e80-8a93-11e9-8033-6163ab2abeda.jpg)
***
## Step 3 create service 
Now, I will create the service, which establishes the connection to the API through routes and an interface file

![servicio](https://user-images.githubusercontent.com/31752725/59159754-c6b3ab80-8a93-11e9-949d-35e88325b4f5.jpg)
***

## Step 4 create interface 
We create an interface which saves the data sent from the API

![Interfaz u](https://user-images.githubusercontent.com/31752725/59159753-c61b1500-8a93-11e9-80a9-b28d71553dfc.jpg)
***

Now we create the interface that temporarily stores the data of the gender.

![interfaz g](https://user-images.githubusercontent.com/31752725/59159752-c61b1500-8a93-11e9-8381-53e860199557.jpg)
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
>Now, we install bootstrap and configure the angular.json file, where the next line of code should be entered.

### Install bootstrap
![install bootstrap](https://user-images.githubusercontent.com/31752725/59159751-c5827e80-8a93-11e9-9d80-a85d5d6b204d.jpg)

### Config
![config b](https://user-images.githubusercontent.com/31752725/59159750-c5827e80-8a93-11e9-9906-7a5b6bff625c.jpg)

