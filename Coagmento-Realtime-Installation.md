Note the realtime server does not need to be on the same machine as Coagmento Core.

Ensure you have NodeJS and the NodeJS package manager npm installed. 

Copy over the `config.js.example` to `config.js` as follows:
```
cd realtime
cp config.js.example config.js
```

To install the dependencies for the realtime server, in terminal cd to the realtime directory and run `npm install` as follows

```
cd realtime
npm install
```

To start the server, run `npm start` in the terminal.

Lastly, you need to let Coagmento Core know about the realtime server. Modify the .env file of Coagmento Core to set the environment variable REALTIME\_SERVER.
