### File Structure
As of Lukkit 2.0, Lukkit allows for the use of various structures. Along with this, a plugin.yml similar to that of a Bukkit or Spigot plugin is used. To signify Lukkit plugin files, you must use a **LKT** file, a ZIP file with the .lkt file extension, or a directory ending in .lkt for automatic compression.

## Manual Compression
If you do not need automatic compression for your Lukkit plugin, you can use the following file structure. The basic structure utilizes a single **LKT** file to house the actual Lua program.

When creating your Lukkit plugin, you should first create a single **LKT** directory to house your main files. Inside of this directory, you must create a config.yml file, a plugin.yml file, and a main.lua file. The config.yml file will be automatically loaded into the directory associated with the configuration for your plugin when the plugin is loaded. The main.lua file is used for the actual Lua code (your plugin). More information on the plugin.yml file will be provided further down in the documentation.

**LKT directory (before compression):**
```
myplugin.lkt/
    |--main.lua
    |--config.yml
    \--plugin.yml
```

After your **LKT** directory contains the necessary files, you must compress it into a ZIP file. Once compressed, you may upload the ZIP file into the plugins folder of your server. Once there, it will be correctly interpreted by Lukkit upon loading.

**Full diagram (after loading):**
```
root/
    |--plugins/
        |--Lukkit.jar
        |--Lukkit/
            \--config.yml
        |--mycoolplugin.lkt
        \--mycoolplugin/
            \--config.yml
    \--spigot.jar
```

## Automatic Compression
If you would rather have the plugin compressed automatically, you can instead use a directory for the **LKT** file. Instead of compressing the files yourself, you can also upload the raw **LKT** directory into your plugins folder like so.

**Example:**
```
root/
    |--plugins/
        |--Lukkit.jar
        |--Lukkit/
            \--config.yml
        |--mycoolplugin.lkt
            |--main.lua
            |--plugin.yml
            \--config.yml
    \--spigot.jar
```
However, unlike regular Lukkit plugin, these will not be interpreted when Lukkit first loads. Instead, a player that has acquired operator status must run the command **/lukkit package myplugin.lkt** for the plugin to be compressed, renamed, and verified.

## plugin.yml
Lukkit uses the same plugin.yml file as Bukkit and Spigot plugins, with the exception of only a few slight changes.

**Example:**
```yaml
name: CoolPlugin
main: main.lua
version: 1.3.4-dev

author: jammehcow
authors: [UnwrittenFun, mathulk]

commands:
  cool:
    description: Does something cool
    usage: /<command> [slightly|kindof|really]
    permission: cp.cool
    permission-message: Not cool enough, sorry.

permissions:
  cp.cool:
    description: Makes you cool.
    default: op
  cp.cooler:
    description: Makes you coller than cool.
    default: false
    children:
      cp.cool: true
```