# Development Project Setup
##  directories
Client: src

Server: server

## Build
### Client Sources with Angular-Cl

### Server sources with gulp
gulp uses gulp-typescript > 3 because it supports peer dependency to typescript

### typescript 
same typescript version for client in Angular-Cli and Nodejs-development.

tsconfig.json for client in dir src provided by angular-cli.
tsconfig.json for clientin dir server base.

## Target
Client sources: dist/public
### Configuration of angular.cli.json
````
Property apps: outDir: dist/public
````
Server sources: dist

server.js in dist
routes in dist/routes
models (monngoose) in dist/models
controllers in dist/controller

## IDE
Webstorm 