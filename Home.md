# Step by step tutorial making a CRUD in angular

In this tutorial, I will perform CRUD operations in an angular web application, for the back-end, I will assume that I have an API developed together with its database in ASP.NET and on the front-end I will use angular with the styles of bootstrap.

I am using Visual Studio Code as a tool to build my application.
[Download](https://code.visualstudio.com/)
***
## Step 1. Build UI Application
Now, we create the Web application in Angular 7 that will consume Web API.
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

# app.module.ts
```javaScript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';


import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { UsuarioComponent } from './usuario/usuario.component';

import {HttpClientModule, HttpClient } from '@angular/common/http';
import { RouterModule, Routes } from '@angular/router';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { NewUsuarioComponent } from './new-usuario/new-usuario.component';
import { GeneroComponent } from './genero/genero.component';
import { NewGeneroComponent } from './new-genero/new-genero.component';
import { RegistroComponent } from './registro/registro.component';
import { NewRegistroComponent } from './new-registro/new-registro.component';


const appRoutes: Routes = [
  { path: '',
    component: UsuarioComponent
  },
  {path: 'new',
    component: NewUsuarioComponent
  },
  {path: 'new/:id',
    component: NewUsuarioComponent
  },
  {path: 'genero',
    component: GeneroComponent
  },
  {path: 'newGenero',
    component: NewGeneroComponent
  },
  {path: 'newGenero/:id',
    component: NewGeneroComponent
  },
  {path: 'registro',
    component: RegistroComponent
  },
  {path: 'newRegistro',
    component: NewRegistroComponent
  },
  {path: 'newRegistro/:id',
    component: NewRegistroComponent
  }
]

@NgModule({
  declarations: [
    AppComponent,
    UsuarioComponent,
    NewUsuarioComponent,
    GeneroComponent,
    NewGeneroComponent,
    RegistroComponent,
    NewRegistroComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule,
    FormsModule,
    ReactiveFormsModule,
    RouterModule.forRoot(
      appRoutes
    )
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

``` 
***
After referencing the routes and importing the libraries we configure the app.component.html file, we write the following code. 

# app.component.html
```javaScript
<nav>
  <a routerLink="" routerLinkActive="active">
    <button>Lista de Usuaios</button>
  </a>

  <a routerLink="/new" routerLinkActive="active">
    <button>Regsitro de nuevo usuario</button>
  </a>

  <a routerLink="/genero" routerLinkActive="active">
    <button>Lista de Generos</button>
  </a>

  <a routerLink="/newGenero" routerLinkActive="active">
    <button>Registrar nuevo genero</button>
  </a>

  <a routerLink="/registro" routerLinkActive="active">
    <button>Lista de movimientos</button>
  </a>

  <a routerLink="/newRegistro" routerLinkActive="active">
    <button>Nuevo movimiento</button>
  </a>
  
</nav>
<div style="text-align: center">
  <router-outlet></router-outlet>
</div>
```

***
Now, we install bootstrap and configure the angular.json file, where the next line of code should be entered.

### Install bootstrap
![install bootstrap](https://user-images.githubusercontent.com/31752725/59159751-c5827e80-8a93-11e9-9d80-a85d5d6b204d.jpg)

### Config
![config b](https://user-images.githubusercontent.com/31752725/59159750-c5827e80-8a93-11e9-9906-7a5b6bff625c.jpg)

# Results

### Users list
![r1](https://user-images.githubusercontent.com/31752725/59161289-945f7980-8aa6-11e9-8a99-50266c2f87e1.jpg)

### New User
![r3](https://user-images.githubusercontent.com/31752725/59161290-945f7980-8aa6-11e9-8a8b-2a656340000b.jpg)

### New list
![r4](https://user-images.githubusercontent.com/31752725/59161291-945f7980-8aa6-11e9-8693-080448955d92.jpg)

### Edit

![r5](https://user-images.githubusercontent.com/31752725/59161759-42b9ed80-8aac-11e9-9101-cf9056df0b59.jpg)

![r6](https://user-images.githubusercontent.com/31752725/59161760-43528400-8aac-11e9-8014-8003f2d1df65.jpg)

![r7](https://user-images.githubusercontent.com/31752725/59161761-43528400-8aac-11e9-8e15-27bc7532a222.jpg)