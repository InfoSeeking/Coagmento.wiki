Note, the thumbnail server does not need to be on the same machine as Coagmento Core.

Ensure you have NodeJS and the NodeJS package manager npm installed. 

Copy over the `config.js.example` to `config.js` as follows:
```
cd thumbnail
cp config.js.example config.js
```

And modify the resulting `config.js` file to suit your environment.

To install the dependencies for the thumbnail server, in terminal cd to the thumbnail directory and run `npm install` as follows

```
cd thumbnail
npm install
```

One of the dependencies, [easyimage](https://www.npmjs.com/package/easyimage) requires ImageMagick be installed on the system. [The easyimage npm page](https://www.npmjs.com/package/easyimage) lists the commands for installing on Linux/OSX. If you are setting this up on Windows, install ImageMagick from [their website](http://www.imagemagick.org/script/binary-releases.php).

To start the server, run `npm start` in the terminal.

Lastly, you need to let Coagmento Core know about the thumbnail server. Modify the .env file of Coagmento Core to set the environment variable THUMBNAIL\_SERVER. You can test that the thumbnail server works with a custom artisan command. In the core directory, run the following

```
php artisan thumbnails
```

This should communicate to the thumbnail server to generate a maximum of fifty thumbnails, and then download them to the core server.