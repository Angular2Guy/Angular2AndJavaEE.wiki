# Continous Deployment Setup

The intention is to have a local enviroment with fast redeployment of your code changes. The Wildfly plugin(or your plugin) provides hot code replacement on the server. That makes rapid development of the rest services possible. Angular Cli serves the ui and rebuilds and refreshes the ui on every change. Angular Cli sends the rest calls to the Java EE server that can respond immediately. You have your ui and your rest service on your machine and are able to develop them concurrently. If your rest service needs to call other remote services they need to be stubbed according to the environment your work in.

## Installation
* Jdk 8, Wildfly 10(or an other Java EE6 server), Nodejs 6.9, Eclipse, Maven must be installed.
* Install Angular Cli -> execute on a shell "npm install -g angular-cli@latest"
* Install Eclipse JBoss Plugin "http://download.jboss.org/jbosstools/neon/stable/updates/"
* Add in Eclipse the Server Runtime Environment for Wildfly and connect it to your the wildfly installation.
* Install Eclipse Typescript Plugin "http://eclipse-update.palantir.com/eclipse-typescript/" -> you can omit the step if you use webstorm
* Optionally install Webstorm for the UI.

## Setup
* Check out the project
* Open a shell and cd into the directory carrental-web/src/main/angular2/carrental
* Execute npm install --save-dev angular-cli@latest for Angular Cli installation -> takes some time
* Execute npm install for dependency resolution -> takes some time
* Execute ng serve to start the UI -> http://localhost:4200/ shows the welcome page.
* Add the carrental projects to the wildfly deployment in eclipse
* Start Wildfly in Eclipse

Now you can use the project and get the list and detail routes.