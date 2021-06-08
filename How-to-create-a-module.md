### How does the LockLogin API work?

Before knowing how to start with a LockLogin module, you must know how does the API work.
As in the other plugins, there's a method, you call it and it does things, the difference between LockLogin and these plugins API, is that LockLogin doesn't want a plugin to use its API, why?, security.

So the only way to interact with LockLogin is creating a module, otherwise you won't be able to interact with it.

## Creating your first module

First of all, create a sub-main class, that implements LoaderBootstrap.

```java
package com.mymodule.bukkit;

import eu.locklogin.api.common.injector.classpath.ClassPathAppender;
import eu.locklogin.api.common.injector.classpath.JarInJarClassPathAppender;
import eu.locklogin.api.common.injector.loader.LoaderBootstrap;
import eu.locklogin.api.module.bungee.JavaModule;

public final class MainBootstrap implements LoaderBootstrap {

    private final JavaModule loader;
    private final ClassPathAppender appender;

    public MainBootstrap(final JavaModule loader) {
        this.loader = loader;
        appender = new JarInJarClassPathAppender(getClass().getClassLoader());
    }

    @Override
    public void onEnable() {
        appender.addJarToClasspath(loader.getLockLogin().toPath());
    }

    @Override
    public void onDisable() {
        appender.close();
    }
}
```

Then, create a main class that extends JavaModule.
When importing JavaModule class, you will see there're 3 JavaModule types, one for bukkit, one for bungee and another for velocity, use the one you need.

```java
package com.mymodule.bukkit;

import eu.locklogin.api.common.injector.loader.JarInJarClassLoader;
import eu.locklogin.api.common.injector.loader.LoaderBootstrap;
import eu.locklogin.api.module.bukkit.JavaModule;

public class Main extends JavaModule {

    private final LoaderBootstrap plugin;

    public Main() {
        JarInJarClassLoader loader = new JarInJarClassLoader(getClass().getClassLoader(), "premium.jarinjar");
        plugin = loader.instantiatePlugin("com.mymodule.bukkit.MainBootstrap", JavaModule.class, this);
    }

    /**
     * On module enable logic
     */
    @Override
    public void onEnable() {
        plugin.onEnable();
    }

    /**
     * On module disable logic
     */
    @Override
    public void onDisable() {
        plugin.onDisable();
    }
}
```

## Creating and registering a command

Yes, LockLogin API allows you to create your own command, by default the LockLogin module prefix is $, but you can change this in plugin configuration


```java
import eu.locklogin.api.module.plugin.api.command.Command;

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
    public void processCommand(String arg, Object sender, String... parameters) {
        //TODO: Do something
    }
}
```

```java
public final class MainBootstrap implements LoaderBootstrap {

    private final JavaModule loader;
    private final ClassPathAppender appender;

    public MainBootstrap(final JavaModule loader) {
        this.loader = loader;
        appender = new JarInJarClassPathAppender(getClass().getClassLoader());
    }

    @Override
    public void onEnable() {
        appender.addJarToClasspath(loader.getLockLogin().toPath());

        loader.getManager().registerCommand(new MyCommand());
    }

    @Override
    public void onDisable() {
        appender.close();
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
    public void onEnable() {
        appender.addJarToClasspath(loader.getLockLogin().toPath());

        loader.getManager().registerCommand(new MyCommand());
        loader.getManager().registerListener(new MyListener());
    }
```

## Unregistering listeners or commands

To unregister a listener or command ( unregistered automatically when the module turns off ), you must do the following

```java
    @Override
    public void onDisable() {
        loader.getManager().unregisterCommands();
        loader.getManager().unregisterListeners();

        appender.close();
    }
```

LockLogin API has more features, but it will be better for you to check [javadocs](https://locklogin.eu/javadocs)