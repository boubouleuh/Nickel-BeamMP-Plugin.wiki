## What Is a Nickel Extension?

A Nickel extension allows you to extend the functionality of Nickel while making BeamMP plugin development easier through the Nickel API.  
It provides a cleaner structure, shared utilities, and access to built-in systems.

---

# For Developers
## Setting Up the Development Environment

This section will guide you through setting up your development environment before creating your first Nickel extension.

### Recommended IDE

> **Visual Studio Code** with the **Lua** extension by *sumneko*

### Preparing the Extension

Open the Nickel plugin folder in **Visual Studio Code**, then create a new folder with the name of your extension inside the `/extensions` directory.

> [!NOTE]
> Its important to open the entire folder of Nickel and not just your extension folder so the IDE can see the core variables of Nickel (Making it easier for you)

## Extension structure

This is an example of an extension structure
```bash
├───extensions
│   └───example_extension
│       │   config.toml
│       │   ext_manifest.lua
│       │
│       ├───commands
│       │       testcommand.lua
│       │
│       ├───events --THIS FOLDER IS MANDATORY
│       │   └───console --event category (can be any names)
│       │       └───onConsoleInput --event name
│       │               hamster.lua
│       │
│       └───main
│           │   config.lua
│           │   money.lua
│           │   test.lua
│           │
│           └───globals
│                   mouse.lua
│                   mouse_scream.lua
```
> [!IMPORTANT]
> events folder is MANDATORY since its been looped through by nickel itself to create the events

## How are the files loaded ?
Nickel use a custom loader that make everything magically easier ! But how it work?

```lua:extensions/example_extension/ext_manifest.lua
--ext_manifest.lua

author = 'Bouboule'
description = 'example extension'
version = '1.0.0'
enabled = true
server_scripts = {
    "main/globals/mouse.lua",
    "main/globals/mouse_scream.lua",
    "main/config.lua",
    "main/money.lua",
    "main/test.lua",
    "commands/*",
}
-- The scripts are loaded in order, so money.lua is loaded before test.lua

```
The important part is `server_scripts` — it defines the load order.
For example, mouse.lua defines a `Mouse` global that can only be accessed by files loaded **after it**.
> [!TIP]
> Feel free to read the example extension to understand the system better since the wiki show codes examples based on this system

## Save custom variables

### Persistent Variables in the Database
> [!CAUTION]
> This is subject to change !
This add the field `money` with the default value `0` to the User table of the database. This way keep the value even if the server restart
```lua
local defaultMoney = 0
DatabaseManager:addValue(User, "money", defaultMoney)   -- Add money field to User table

-- Injecting money methods into User class
---@class User
function User:getMoney()
    return tonumber(self.money) or 0
end

function User:setMoney(amount)
    self.money = amount
    return self:save()
end

function User:addMoney(amount)
    local current = self:getMoney()
    self:setMoney(current + amount)
end

function User:removeMoney(amount)
    local current = self:getMoney()
    self:setMoney(current - amount)
end
```
You can now use these methods anywhere in your plugin to manage user money

### Runtime Variables (Temporary)

This save the variable on runtime, temporary until a restart or hotreload occur
```lua
SessionManager.set(beammpid, "bypassNametags", "off")
local currentValue = SessionManager.getData(beammpid, "bypassNametags")
```

## Adding configuration
Yes it is that simple ! You just load it that way and then you can retrieve it anywhere.
```lua
local defaultConfig = {
    auto_add_money = true,
}

ExampleConfig = ExtensionsManager.configManager.loadConfig(defaultConfig, "/config.toml")
```
To retrieve the value :
```lua
ExampleConfig.get("auto_add_money")
```
The configuration file will generate automatically into your extension folder