## Managing groups with GroupManager

## Get Started

To manage groups through the GroupManager properly, you have to import the `GroupManager` first.
```php
use r3pt1s\groupsystem\group\GroupManager;
```

### Group Class

This [class](https://github.com/r3pt1s/GroupSystem/blob/main/src/r3pt1s/groupsystem/group/Group.php) contains data of a group.

### Get a Group

To get a group by its name, you have to access the `GroupManager` and call the method `GroupManager->getGroupByName()`.
```php
$group = GroupManager::getInstance()->getGroupByName("Admin"); # We use 'Admin' for example
```
This method returns either the `Group` object or null, if the group does not exist.

### Create a Group

To create a group, you have to access the `GroupManager` and call the method `GroupManager->createGroup()`.
```php
# Replacements: {name} = Username, {msg} = Chat message
GroupManager::getInstance()->createGroup(new Group(
    "Moderator",
    "§c§lModerator §r§8| §c{name}", # This is the name tag
    "§c§l{name}", # This is the display name
    "§c§lModerator §r§8| §c{name} §r§8» §f{msg}", # This is the chat format
    "§c", # This is the color code (can be used for your own scoreboard)
    ["pocketmine.command.ban"] # Those would the permissions which the group would have
));
```

### Remove a Group

To remove a group, you have to access the `GroupManager` and call the method `GroupManager->removeGroup()`.

First we have to get a group by its name.
```php
$group = GroupManager::getInstance()->getGroupByName("Moderator"); # We use 'Moderator' for example
```
Then we have to call the method `GroupManager->removeGroup()` and provide the group as a parameter.
```php
GroupManager::getInstance()->removeGroup($group);
```

### Edit a Group

To remove a group, you have to access the `GroupManager` and call the method `GroupManager->editGroup()`.

First we have to get a group by its name.
```php
$group = GroupManager::getInstance()->getGroupByName("Moderator"); # We use 'Moderator' for example
```
Then we have to call the method `GroupManager->editGroup()` and provide the group and your new data as parameters.
```php
GroupManager::getInstance()->editGroup($group, "newNameTag", "newDisplayName", "newChatFormat", "newColorCode", ["new", "Permissions"]);
```

### Get the default Group

To get the default group, you have to access the `GroupManager` and call the method `GroupManager->getDefaultGroup()`.
```php
$defaultGroup = GroupManager::getInstance()->getDefaultGroup();
```

### Check if a group exists

To check if a group exists, you have to access the `GroupManager` and call the method `GroupManager->isGroupExisting()`.
```php
$exists = GroupManager::getInstance()->isGroupExisting("Moderator"); # We use 'Moderator' for example
```
This method either returns true if the group exists and false if the group does not exist.

### Get all Groups

To get all groups, you have to access the `GroupManager` and call the method `GroupManager->getGroups()`.
```php
$groups = GroupManager::getInstance()->getGroups();
```