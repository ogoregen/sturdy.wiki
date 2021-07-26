Welcome to the sturdy wiki!

Sturdy, being inspired by Django, adopts Model-View-Controller design pattern.

All requests are directed to index.php (specified in .htaccess) where the page is constructed by matching the requested url to the app's urls specified in urls.php (the view of the url is called). Response 404 is given if an url not defined in urls.php is requested.