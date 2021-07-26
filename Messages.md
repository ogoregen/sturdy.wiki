_[core/messages.php](https://github.com/ogoregen/sturdy/blob/main/sturdy/Messages.php)_

Cookie based messages that can be retrieved from different views after redirecting.
```php
require "sturdy/messages.php";
```
## Creating a Message
```php
addMessage("lbr-alert-success", "This is a success message.");
```
## Retrieving Messages
```php
$messages = getMessages();
```
Upon retrieving, messages are deleted.
## Displaying Messages
```php
<?php foreach($messages as $message): ?>
  <div class="lbr-alert <?php echo $message["level"] ?>">
    <p><?php echo $message["body"] ?></p>
  </div>
<?php endforeach ?>
```