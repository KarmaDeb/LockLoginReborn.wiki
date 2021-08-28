### How does the LockLogin API work?

Before knowing how to start with a LockLogin module, you must know how does the API work.
As in the other plugins, there's a method, you call it and it does things, the difference between LockLogin and these plugins API, is that LockLogin doesn't want a plugin to use its API, why?, security.

So the only way to interact with LockLogin is creating a module, otherwise you won't be able to interact with it.

## Creating your first module


First, create a main class that extends PluginModule.

```java
package com.mymodule.bukkit;

import eu.locklogin.api.common.injector.loader.JarInJarClassLoader;
import eu.locklogin.api.common.injector.loader.LoaderBootstrap;
import eu.locklogin.api.module.PluginModule;

public class Main extends PluginModule {

    /**
     * On module enable logic
     */
    @Override
    public void enable() {
        //Do something
    }

    /**
     * On module disable logic
     */
    @Override
    public void disable() {
        //Do something
    }
}
```

## Creating and registering a command

Yes, LockLogin API allows you to create your own command, by default the LockLogin module prefix is $, but you can change this in plugin configuration


```java
import eu.locklogin.api.module.plugin.api.command.Command;
import eu.locklogin.api.module.plugin.javamodule.sender.ModuleSender;

public final class MyCommand extends Command {

    public MyCommand() {
        super("My command description", "label1", "lbl1", "lab1");
    }

    /**
     * Process the command when
     * its fired
     *
     * @param arg        the used argument
     * @param sender     the command sender
     * @param parameters the command parameters
     */
    @Override
    public void processCommand(String arg, ModuleSender sender, String... parameters) {
        //TODO: Do something
    }
}
```

```java
public final class Main extends PluginModule {

    @Override
    public void enable() {
        getManager().registerCommand(new MyCommand());
    }

    @Override
    public void disable() {
        getConsole().sendMessage("Beep boop, &cdisabling");
    }
}
```

## Registering event listeners

Events are an effective way to listen when something happens on the plugin, like an user creates his account or an user quits the server


```java

import eu.locklogin.api.module.plugin.api.event.util.EventListener;

public final class MyListener implements EventListener {


    @ModuleEventHandler(priority = ModuleEventHandler.Priority.LAST)
    public void onAuth(UserAuthenticateEvent e) {
        //TODO: Do something
    }

    @ModuleEventHandler(priority = ModuleEventHandler.Priority.AFTER, after = "OtherModuleName")
    public void onAuth(UserPostJoinEvent e) {
        //TODO: Do something
    }
}
```

```java
    @Override
    public void enable() {
        getManager().registerCommand(new MyCommand());
        getManager().registerListener(new MyListener());
    }
```

## Unregistering listeners or commands

To unregister a listener or command ( unregistered automatically when the module turns off ), you must do the following

```java
    @Override
    public void disable() {
        getManager().unregisterCommands();
        getManager().unregisterListeners();
    }
```

## Module.yml

Before compiling and using the module, you will need to setup a module.yml so LockLogin
can read it and use the module.yml information to load your module.

The module.yml looks like this:
```yaml
name: ModuleName
version: ModuleVersion
description:
  - "This is the module"
  - "description, it can be a string"
  - "an array or even a list"
load: PREPLUGIN #You can also use POSTPLUGIN
author: ModuleAuthor
update_url: "https://mydomain.com/modulename/" #There must exist a latest.txt file
loader_bukkit: path.to.my.main.class.for.bukkit.extending.PluginModule
loader_bungee: path.to.my.main.class.for.bungee.extending.PluginModule
loader_velocity: path.to.my.main.class.for.velocity.extending.PluginModule
```
### latest.txt format
```
1.0.0
https://mydomain.com/modulename/Latest.jar
```

LockLogin API has more features, but it will be better for you to check [javadocs](https://locklogin.eu/javadocs)