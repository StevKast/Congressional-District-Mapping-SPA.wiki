This website can be deployed anywhere that supports a PHP server. There is one PHP file (index.php) that sole purpose is to serve the index.html page. The reason for this is to prevent cross-origin errors from loading the data through ajax.

To deploy somewhere copy all the files to a folder on your webserver of choice. Once the server is started there should be no other maintenance.