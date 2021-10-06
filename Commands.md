# LockLoginAPI commands
LockLogin allows you to create your own command managed by LockLogin. This command will be visible only by LockLogin.

## Getting started

First of all, you should create a class that extends Command object

```java
public final class MyCommand extends Command {

    public MyCommand() {
        super("My command description", "label1", "alias1", "alias2" /*You can add an infinite number of alias*/);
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
        if (parameters.length == 0) {
            sender.sendMessage("&cPlease provide an argument");
        } else {
            sender.sendMessage("&bHello " + parameters[0]);
        }
    }
}
```

## Registering the command

Obviously the command won't work by just creating the command class, you must register in your ModulePlugin class

```java
public class Main extends PluginModule {

    /**
     * On module enable logic
     */
    @Override
    public void enable() {
        getPlugin().registerCommand(new MyCommand());
    }

    /**
     * On module disable logic
     */
    @Override
    public void disable() {
        getPlugin().unregisterCommand(new MyCommand());
    }
}
```