# Requirements
## Build system with gulp
## Frontend Framework Angular 2
actual release is RC6 on 06.09.2106.
## SASS is the tool of the choice for presentation

# Yeoman-Generator with Fountainjs
## [yeoman](http://yeoman.io/)
Yeoman is a generic scaffolding system allowing the creation of any kind of app and uses Node.js.


```npm install -g yo```

installed is version 1.8.5 of yeoman on 06.09.2016.

##[Fountainjs Angular 2 Generator](http://fountainjs.io/)
Fountain is a new Yeoman generator allowing the user to choose the most structurant technologies you'll use:

* Web framework
* Module and dependency management
* JavaScript version
* Style (CSS) meta-language

```npm install -g yo generator-fountain-webapp```

Generator Konfiguration:
? Which JavaScript framework do you want? Angular 2
? Which module management do you want? SystemJS with JSPM
? Which JS preprocessor do you want? TypeScript
? Which CSS preprocessor do you want? SASS
? Which Continuous Integration platform do you want? (Press <space> to select)
? Do you want a sample app? Ngrx/store TodoMVC
? Would you like a router? @angular/router
? May fountainjs.io anonymously report usage statistics to improve the tool over time? Yes

Git is needed from project-path in cmdline to install npm-modules.
@angular is missing ?

```npm run serve```

localhost:3000 Browser-Shows loading...

Console-Error:
     
* Failed to load resource: the server responded with a status of 404 (Not Found)
http://localhost:3000/jspm_packages/system.js
* Uncaught ReferenceError: SystemJS is not defined
jspm.browser.js:1 
* Uncaught ReferenceError: SystemJS is not defined
jspm.config.js:1     
* Uncaught ReferenceError: System is not defined
localhost/:33 

**Maybe it is an Installation-Problem with Github-Remote-Repository ?**

optional jspmpackages and typings are not installed.

# Angular-Cli
## [Angular-Cli](https://cli.angular.io/)
A Command-Line Interface for Angular
Derived from ember-cli. Angular-CLI is developed in the context of Angular 2.
New Version changed from brocoli to webpack and is under construction at the moment.
Webpack is an Alternative to systemJS.

```npm install -g angular-cli```