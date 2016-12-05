# Source directories
client: src
server: server

# Build
## Client build
the project is build by **ng build** with [Angular-Cli](https://cli.angular.io/)

## Server build
the server is build by **gulp**
gulp uses gulp-typescript > 3 because it supports peer dependency to typescript. This is a breaking change compared with the versions < 3.

## Typescript 
same typescript version for client in Angular-Cli and Nodejs-development.

tsconfig.json for client in dir src provided by angular-cli.
tsconfig.json for clientin dir server base.

# Target dir
client sources: dist/public

# Configuration of [angular.cli.json](https://github.com/marclabud/behandlungsjournal/wiki/Angular-Cli)

server sources: dist

server.js in dist
routes in dist/routes
models (monngoose) in dist/models
controllers in dist/controller

# IDE
Webstorm 