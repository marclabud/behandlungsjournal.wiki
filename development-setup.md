# development Project Setup
##  source directories
client: src

server: server

## build
### client Sources with Angular-Cl

### server sources with gulp
gulp uses gulp-typescript > 3 because it supports peer dependency to typescript. This is a breaking change compared with the versions < 3.

### typescript 
same typescript version for client in Angular-Cli and Nodejs-development.

tsconfig.json for client in dir src provided by angular-cli.
tsconfig.json for clientin dir server base.

## target dir
client sources: dist/public
### configuration of angular.cli.json
````
property apps: outDir: dist/public
````
server sources: dist

server.js in dist
routes in dist/routes
models (monngoose) in dist/models
controllers in dist/controller

## IDE
Webstorm 