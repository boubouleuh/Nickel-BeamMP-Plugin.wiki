## What Is a Nickel Extension?

A Nickel extension allows you to extend the functionality of Nickel while making BeamMP plugin development easier through the Nickel API.  
It provides a cleaner structure, shared utilities, and access to built-in systems.

---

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