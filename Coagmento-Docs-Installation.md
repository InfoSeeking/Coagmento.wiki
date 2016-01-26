Coagmento Docs is built using [Etherpad Lite](https://github.com/ether/etherpad-lite). Once Etherpad lite is installed, you need only change a few settings in settings.json.  

Etherpad does not have to be running on the same server as Coagmento Core. However, both the Etherpad server and Coagmento Core must be running on servers with the same root domain since authentication is done through shared domain cookies. For example, if you have your Coagmento core application running on `example.com`, then you should put Etherpad on either the same server, or have a subdomain like `docs.example.com` point to the Etherpad server.

We highly recommend you change `requireSession` to true to ensure that only documents created from Coagmento are accessible.

We recommend you use MySQL as the database, so change `dbType` and `dbSettings` accordingly.

Once the Etherpad server is running change the .env file in Coagmento Core and set the `ETHERPAD_SERVER` and `ETHERPAD_APIKEY` environment variables.