##  Sources
Client sources: src

Server sources: server

## Transformation
Client sources to target: Angular-Cli

Server sources to target: gulp ts
files to move listed in tsconfig in property files

uses gulp-typescript > 3 
reason supports peer-dependency to typescript
same typescript version for client in Angular-Cli and Nodejs-development

gulp-typescript < 3 is linked with typescript 1.8.10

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

provided by gulp task ts

## Typescript
client tsconfig in dir src provided by angular-cli
server tsconfig in dir server base

## IDE
Webstorm 