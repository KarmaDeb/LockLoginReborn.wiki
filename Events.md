The LockLogin API has some events to make it easier for you to listen for when something happens, anyway, you can create your own event and offer it as API so more modules can use your events. It's relative funny how similar this is to the bukkit API right? I made it so it will be easier for developers to use my API. Let's start

# Creating my own event
The only thing you will need is basic knowledge of java, nothing more.

1. Create a class with the name of the event, which extends eu.locklogin.api.module.plugin.api.event.util.Event
```java
public final class ClientFastAuthEvent extends Event {
     
     private final Object eventObj;
     private boolean handled = false;
     
     /**
     * Initialize the event
     *
     * If your event is called from another
     * event, please make use of the "getEvent()"
     * method, so external APIs can use it to reflect
     * into the original event. Otherwise, parse eventOwner
     * as null.
     */
     public ClientFastAuthEvent(final Object eventOwner) {
         eventObj = eventOwner;
     }
     
     /**
     * Check if the event has been handled
     *
     * @return if the event has been handled
     */
     @Override
     public final boolean isHandled() {
         return handled;
     }

     /**
     * Set the event handle status
     *
     * @param status the handle status
     */
     @Override
     public final void setHandled(boolean status) {
         handled = status;
     }
     
     /**
     * Get the event instance
     *
     * @return the event instance
     */
    @Override
    public final @Nullable Object getEvent() {
        return eventObj;
    }
}
```
2. Fill your custom events with anything you need
```java
public final class ClientFastAuthEvent extends Event {
     
     private final Object eventObj;
     private final ModulePlayer client;
     private boolean handled = false;
     
     /**
     * Initialize the event
     *
     * If your event is called from another
     * event, please make use of the "getEvent()"
     * method, so external APIs can use it to reflect
     * into the original event. Otherwise, parse eventOwner
     * as null.
     */
     public ClientFastAuthEvent(final Object eventOwner, final ModulePlayer player) {
         eventObj = eventOwner;
         client = player;
         command = cmd;
     }
     
     public final ModulePlayer getPlayer() {
         return player;
     }

     /**
     * Check if the event has been handled
     *
     * @return if the event has been handled
     */
    @Override
    public final boolean isHandled() {
        return handled;
    }

    /**
     * Set the event handle status
     *
     * @param status the handle status
     */
    @Override
    public final void setHandled(boolean status) {
        handled = status;
    }
 
     /**
     * Get the event instance
     *
     * @return the event instance
     */
    @Override
    public final @Nullable Object getEvent() {
         return eventObj;
    }
}
```
3. Calling the event
```java
public class JoinListener implements EventListener {

    private final static Map<String, BPremiumUtils> utilMap = new HashMap<>();

    @ModuleEventHandler(priority = ModuleEventHandler.Priority.LAST)
    public void onJoin(UserPreJoinEvent e){
        ModulePlayer player = e.getPlayer();
        MyConfigurationObject configuration = new MyConfigurationObject();
        if (configuration.hasFastLogin(player.getUUID())) {
            ClientFastAuthEvent event = new ClientFastAuthEvent(e, player);
            JavaModuleManager.callEvent(event);

            if (!event.isHandled()) {
               player.requestLogin();
            }
        }
    }
}
```
# Default events

The plugin events are divided in 2 categories:
- plugin
- user

Each category contains what it's name says, plugin and user related events.

