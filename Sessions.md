## Get Started

To manage player sessions properly, you have to import the `Session` object first.
```php
use r3pt1s\groupsystem\session\Session;
```

### Session Class

This [class](https://github.com/r3pt1s/GroupSystem/blob/main/src/r3pt1s/groupsystem/session/Session.php) contains data of a player.

### PlayerGroup Classes

This [class](https://github.com/r3pt1s/GroupSystem/blob/main/src/r3pt1s/groupsystem/player/PlayerRemainingGroup.php) contains data of a remaining group from a player.

This [class](https://github.com/r3pt1s/GroupSystem/blob/main/src/r3pt1s/groupsystem/player/PlayerGroup.php) contains data of the current group from a player.


### Get a session

To get a session of a player, you have to access the `Session` object and call the method `Session::get()`.

You can use a `Player` object or a string as a parameter.
```php
$session = Session::get("r3pt1s"); # String example
$session = Session::get($player); # Player object example
```

### Get all sessions

To get every session in the cache, you have to access the `SessionManager` and call the method `SessionManager->getSessions()`.
```php
$sessions = SessionManager::getInstance()->getSessions();
```

### Session initialization

If you use `MySQL` as a provider, the data is being loaded asynchronous and this could be a problem if the player is offline or the process of fetching the data is not finished.

You can use the method `Session->onLoad()` to get the data if it is not finished or the player is not connected.

If you use this method and the player is online and the data is successfully fetched, you can also use this method to get his data.
```php
Session::get("r3pt1s")->onLoad(function(PlayerGroup $currentGroup, array $groups, array $permissions): void {
    # This is the closure which will be called when the data is fetched.
})
```

### Timeunits
| Alias | Unit   |
|-------|--------|
| y     | Year   |
| m     | Month  |
| w     | Week   |
| d     | Day    |
| h     | Hour   |
| M, i  | Minute |
| s     | Second | 

### Add a group

To add a group to a player, you have to get the `Session` of a player and then call the method `Session->addGroup()`.
```php
# NULL as a time parameter is permanently

# Add a group permanently
$session->addGroup(new PlayerRemainingGroup(
    GroupManager::getInstance()->getGroupByName("Moderator"), # We use 'Moderator' for example
    null # You don't have to set a NULL here.
));

# Add a group temporarily
$session->addGroup(new PlayerRemainingGroup(
    GroupManager::getInstance()->getGroupByName("Moderator"), # We use 'Moderator' for example
    "1M" # We want that the player will have the Moderator group for 1 month
));
```

To see if it was successful, there is a second parameter which is a `Closure`.
```php
$session->addGroup(
    new PlayerRemainingGroup(
        GroupManager::getInstance()->getGroupByName("Moderator"), # We use 'Moderator' for example
       "1M" # We want that the player will have the Moderator group for 1 month
    ),
    function(bool $success): void {
        # Here you can do your things and check if it was successful
    }
);
```

### Remove a group

To remove a group from a player, you have to get the `Session` of a player and then call the method `Session->removeGroup()`.

You can provide a `PlayerRemainingGroup` object or a `Group` object as a parameter for the group.
```php
$session->removeGroup(GroupManager::getInstance()->getGroupByName("Moderator")); # We use 'Moderator' for example
```

To see if it was successful, there is a second parameter which is a `Closure`.
```php
$session->removeGroup(
    GroupManager::getInstance()->getGroupByName("Moderator"), # We use 'Moderator' for example
    function(bool $success): void {
        # Here you can do your things and check if it was successful
    }
);
```

### Set a group

To set the group of a player, you have to get the `Session` of a player and then call the method `Session->setGroup()`.
```php
# NULL is permanently

# Set the group permanently
$session->setGroup(new PlayerGroup(
    GroupManager::getInstance()->getGroupByName("Moderator"), # We use 'Moderator' for example
    null # You don't have to set a NULL here.
));

# Set the group temporarily
$session->setGroup(
    new PlayerGroup(GroupManager::getInstance()->getGroupByName("Moderator")), # We use 'Moderator' for example
    Utils::convertStringToDateFormat("1h") # This is a cool method, with this method you can add timeunits to a DateTime
    # We use '1h' for example, so the player will have the Group only for 1 hour.
);
```

### Get the current group

To get the current group of a player, you have to get the `Session` of a player and then call the method `Session->getGroup()`.
```php
$group = $session->getGroup();
```
This method returns either the `PlayerGroup` object or null, if the data has not been loaded yet.

### Get the next highest group

To get the next highest group of a player, you have to get the `Session` of a player and then call the method `Session->getNextHighestGroup()`.
```php
$group = $session->getNextHighestGroup();
```
This method returns either the `PlayerRemainingGroup` object or null, if the data has not been loaded yet or if there are no other groups.

### Check if a player has a group

To check if a player has a group, you have to get the `Session` of a player and then call the method `Session->hasGroup()`.

You can use a `PlayerGroup` object, `Group` object or a string as a parameter.
```php
$has = $session->hasGroup("Moderator"); # We use 'Moderator' for example
```

### Skip the current group

To skip the current group of a player, you have to get the `Session` of a player and then call the method `Session->nextGroup()`.
```php
$session->nextGroup();
```
If the player has other groups, the next highest group will be chosen. But if the player has no other groups, the group will set to default.

### Add a permission

To add a permission to a player, you have to get the `Session` of a player and then call the method `Session->addPermission()`.
```php
$session->addPermission("pocketmine.command.ban");
```

### Remove a permission

To remove a permission from a player, you have to get the `Session` of a player and then call the method `Session->removePermission()`.
```php
$session->removePermission("pocketmine.command.ban");
```

### Update the player

To update the player (Name tag, Display name...), you have to get the `Session` of a player and then call the method `Session->update()`.
```php
$session->update();
```

### Reload permissions

To reload the permissions of a player, you have to get the `Session` of a player and then call the method `Session->reloadPermissions()`.
```php
$session->reloadPermissions();
```