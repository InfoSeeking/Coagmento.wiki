Note, the thumbnail server does not need to be on the same machine as Coagmento Core.

Ensure you have NodeJS and the NodeJS package manager npm installed. To install the dependencies for the thumbnail server, in terminal cd to the thumbnail server directory and run `npm install` as follows

```
cd thumbnail
npm install
```

On Windows, one of the dependencies ((lwip)[https://github.com/EyalAr/lwip]) requires Visual Studio 2013 Express or later to build properly.

To start the server, run `npm start` in the terminal.