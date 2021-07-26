Model classes represent database tables, and their instances database records. After they are created in [models.php](https://github.com/ogoregen/allegro/blob/main/src/models.php), the corresponding database table needs to be created manually.

A model representing an user is used for demonstration in this document.

## Model structure:

```php
class User extends Model{

    public $id;        //
    public $email;     //
    public $password;  //
    public $firstName; //
    public $lastName;  // database fields as class properties as they appear in the database

    function fullName(){ //utility methods can be created

        return $this->firstName." ".$this->lastName;
    }
}
```

## Creating a record:

```php
$newUser = new User();
$newUser->email = "newuser@example.com";
$newUser->firstName = "new";
$newUser->lastName = "user";
$newUser->save(); //it's now in the database!
```

## Fetching and updating a record:

```php
$user = User::get("email = newuser@example.com");
//do whatever you'd like, such as changing a field:
$user->email = "newmail@example.com";
$user->save();
```

## Filtering records:

```php
$users = User::filter("firstName = 'John'"); //all users with the name john
```

## Fetching all records:

```php
$users = User::all(); //all users
```

## Checking if a record exists:

```php
if(User::exists("email = test@example.com"){
  //do things
}
```

## Deleting records

**Delete specific object**
```php
$user->delete();
```

**Delete one or more**
```php
User::deleteWhere("id > 3");
```