As of LockLogin 1.13.16 you can implement API cards. These cards contains information to comunicate the plugin and your module.

For example, you can create (in your module) a card named 'logged', and in the plugin, consume that card and perform an action over the card container. I know you did not understand anything, so... let me explain you what I am talking about.

# In your module
```java
public class TeleportCard extends APICard<ModulePlayer> {
    
    private ModulePlayer player;

    /**
     * Initialize the teleport card
     *
     * @param module the module owning this card
     * @param client the client managed in this card
     */
    public TeleportCard(final PluginModule module, final ModulePlayer client) {
        super(module, "teleport");
        player = client;
    }

    /**
     * Update the card object
     *
     * @param update the update value
     */
    @Override
    protected final void update(final ModulePlayer update) {
        if (CurrentPlatform.getServer().isValid(update)) {
            player = update;
        }
    }

    /**
     * Get the card value
     *
     * @return the card value
     */
    @Override
    public final ModulePlayer get() {
        return player;
    }
}
```

```java
public final class Listener implement EventListener {

    private final PluginModule module;

    public Listener(final PluginModule owner) {
        module = owner;
    }
 
    public void onAuth(UserAuthenticateEvent e) {
        ModulePlayer player = e.getPlayer();
        TeleportCard card = new TeleportCard(module, player);

        module.queueCard(card);
    }
}
```

# In your plugin
```java
public class Main extends JavaPlugin {
    
    @Override
    public void onEnable() {
        PluginModule contact = null;
        for (PluginModule module : ModuleLoader.getModules()) {
             if (module.name().equals("MyModuleName"))
                 contact = module;
        }

        if (contact != null) {
            new Thread(() -> {
                while (contact.consumeCard("teleport")) {
                    APICard<ModulePlayer> card = contact.getCard("MyModuleName:teleport");
                    if (card != null) {
                        ModulePlayer player = card.get();
                        UUID id = player.getUUID();

                        Player player = getServer().getPlayer(id);
                        if (player != null && player.isOnline()) {
                            getServer().getScheduler().runTask(this, () -> {
                                player.teleport(/* idk */);
                            })
                        }
                    }
                }
            })
        }
    }
}
```

Of course you can implement it in a way it gets looped unlimitedly. This is just an example...

By default LockLogin provides you with theese APICards;

| Card           | Type            | Description     |
|-               |-                |-                |
| ClientCard     | ModulePlayer    | This card can be used by any plugin and its module to perform an action on a player and this action is always under the same conditions |
| MultiQueueCard | Set of APICard  | This card can be used when you need to send more than one API card containing more than one type of data in a single queue. I recommend always creating a class wrapper specified for this, but if you don't want to, here's the option |
| QueueCard      | Any object      | This card can be used always, it can contain any kind of object, including class wrappers of data |