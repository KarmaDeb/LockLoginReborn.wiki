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
        APICard.addCardListener(new CardAdapter() {
            /**
             * When a card has been completely queued
             *
             * @param event the card queue event wrapper
             */
            @Override
            public void cardPostQueued(CardPostQueueEvent event) {
                //The APICard owner module
                PluginModule module = event.getModule();
                //Where the APICard is stored, it's usually the same as 'getModule'
                PluginModule container = event.getContainer();

                //The APICard name identifier
                String identifier = event.getIdentifier();
                
                if (container.consumeCard(module, identifier)) {
                    //Make the module consume the card and remove it from the queue, so it can
                    //be loaded using the getCard method
                    
                    APICard<ModulePlayer> card = container.getCard(module, identifier);
                    
                    UUID id = card.get().getUUID();
                    Player player = getServer().getPlayer(id);
                    
                    player.teleport(/* somewhere */);
                }
            }
        });
    }
}
```

Please note in the previous example the plugin only listens when a card is queued completely. But the correct way to read cards is using PluginModule#consumeCard(String) method and then using the PluginModule#getCard(String) method. Consuming a card means that the card will be removed from the queue cards and put to a temporal field to be accessed usin getCard method. Not doing that could cause errors and high memory usage.


A correct way of listening plugin ABC cards would be this
```java
while (true) {
    if (module.consumeCard("teleport")) {
        APICard<ModulePlayer> card = module.getCard("teleport");

        //Do whatever you want
    }
}
```

Or this:
```java
String[] identifiers = new String[]{"teleport", "another_example"}

//Inside an async task
while (true) {
    for (String str : identifiers) {
        module.consumeCard(str);
    }
}
//Outside the async task

APICard.addCardListener(new CardAdapter() {
  /**
   * When a card has been completely queued
   *
   * @param event the card queue event wrapper
   */
  @Override
  public void cardPostQueued(CardConsumedEvent event) {
    //The APICard owner module
    PluginModule module = event.getModule();
    //Where the APICard is stored, it's usually the same as 'getModule'
    PluginModule container = event.getContainer();

    //The APICard name identifier
    String identifier = event.getIdentifier();

    APICard < ModulePlayer > card = container.getCard(module, identifier);

    UUID id = card.get().getUUID();
    Player player = getServer().getPlayer(id);

    player.teleport( /* somewhere */ );
  }
});

or you could even use the provided card event handler like this:

```java
/**
 * When a card has been completely queued
 *
 * @param event the card queue event wrapper
 */
@Override
public void cardPostQueued(CardPostQueueEvent event) {
    PluginModule container = event.getContainer();
    container.consumeCard(identifier);
}
```

```

By default LockLogin provides you with theese APICards;

| Card           | Type            | Description     |
|-               |-                |-                |
| ClientCard     | ModulePlayer    | This card can be used by any plugin and its module to perform an action on a player and this action is always under the same conditions |
| MultiQueueCard | Set of APICard  | This card can be used when you need to send more than one API card containing more than one type of data in a single queue. I recommend always creating a class wrapper specified for this, but if you don't want to, here's the option |
| QueueCard      | Any object      | This card can be used always, it can contain any kind of object, including class wrappers of data |