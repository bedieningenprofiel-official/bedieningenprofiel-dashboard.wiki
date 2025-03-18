### Installing xDebug

To install xDebug, I would actually recommend that you have PHP installed through [Brew](). This skips unnecessary complications when trying to enable xDebug.

But for anyone who is (somehow lazy since it's easier) to install brew and php through brew, an installation guide.

#### Windows (Binary)

* For windows you can actually just [download](https://xdebug.org/download) the windows binary.
* After that you want to paste the output of phpinfo(); into the input field (It has to be the html version)

You can get this by just running a php file in the browser by using the less superior Xampp. Or you could use the built in php server.

#### MacOS (Brew)

Brew PHP should have PECL installed which you can use to install xDebug;

`pecl install xdebug`

***

When it's installed you want to do the following to your environment file;

* Change your `DB_DATABASE` value to something like `bedieningenprofiel_laravel_test`

Why you might ask? Well the database remigrates everything, so here we are making sure its not deleting anything important.

***

### Further configuration

For further configuration I would recommend looking up your IDE's documentation on how to setup/run the debugger.