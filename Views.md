## Creating Views

A view represents a page that is rendered or an action like logging out. It processes data and passes them to templates or redirects to another view. Templates contain html and may render php variables passed to them.

Views are functions in [views.php](https://github.com/ogoregen/allegro/blob/main/src/views.php). They also need to be added to the urls array in [urls.php](https://github.com/ogoregen/allegro/blob/main/src/urls.php):

```php
$urls = [
   //...
   "pathToView" => "nameOfView"
];
```

This record defines a view that is served on `localhost/pathToview` by the function `nameOfView`.

### A view rendering a template:

```php
function ourNewView(){

   $context = [
      //this array is for data that will be used in the template
      "fruit" => "apple",
      "color" => "green
   ];
   render("ourNewTemplate.php", $context)
   //or if you're not passing variables:
   render("ourNewTemplate.php");
}
```

### A view redirecting:

```php
function ourNewView(){

   //do some business stuff
   header("Location: /"); //redirect home
}
```