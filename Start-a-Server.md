Town MMO is separated into two portions: the server, and the client. If you git clone the project, you get both. Or you can go to the newest release ([here](https://github.com/johnward2/town-mmo/releases)) and downloading just the part you need.

The server portion of the Town MMO application requires the following dependencies to be installed before beginning:
* [node.js](https://nodejs.org/en/)
* [mongodb](https://docs.mongodb.org/manual/installation/)

We will also be using node.js packages socket.io and mongojs. To install these, run:

    npm install socket.io

and

    npm install mongojs


Then, the mongodb server needs to be run by navigating to the server application folder and running

    mongodb --dbpath .

And then the server is started by running

    node app.js