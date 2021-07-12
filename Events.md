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
# Plugin events
| Event 	| Description 	| Methods 	|
|-	|-	|-	|
| MigrationRequestEvent 	| This event is fired when the plugin<br>starts to migrate an account from an<br>AccountManager to another one 	| #getSource<br>#getTarget 	|
| ModuleStatusChangeEvent 	| This event is fired when a module changes<br>his status to loaded or unloaded 	| #getStatus<br>#getModule<br>#getLoader 	|
| PluginProcessCommandEvent 	| This event is fired when the plugin process<br>a module command 	| #getArgument<br>#getParameters<br>#getSender 	|
| PluginStatusChangeEvent 	| This event is fired when the plugin changes<br>his status to loaded, unloaded, reload_start,<br>reload_end or update_start, update_end 	| #getStatus 	|
| UpdateRequestEvent 	| This event is fired when the plugin requests<br>to update himself 	| #getSender<br>#canPerformUnsafeUpdate ( deprecated ) 	|

# Client events
| Event 	                    | Description 	                | Methods 	|
|-	                            |-	                            |-	        |
| AccountCloseEvent             | This event is fired when an account is closed but the player stills in the game     | #getPlayer<br>#getIssuer |
| AccountCreatedEvent 	        | This event is fired when an account is created 	| #getPlayer 	|
| AccountRemovedEvent           | This event is fired when an account is removed    | #getRemovedAccount<br>#getIssuer  |
| SessionInitializationEvent 	| This event is fired when the plugin initializes<br>a client session 	| #getPlayer<br>#getSession 	|
| UserAuthenticateEvent 	    | This event is fired when a player tries authenticate<br>his credentials:<br>- Register<br>- Login<br>- Pin<br>- 2FA 	| #getPlayer<br>#getAuthType<br>#getAuthResult<br>#getAuthMessage 	|
| UserHookEvent 	            | This event is fired when a player is hooked by the plugin.<br><br>This event is fired before his session is created, but is<br>recognized by LockLogin as an humman valid player 	| #getPlayer 	|
| UserJoinEvent 	            | This event is fired when a player joins the server, before validating<br>he's secure and is valid for the server 	| #getIp<br>#getAccountId<br>#getName 	|
| UserPostJoinEvent 	        | This event is fire when the player account has been completely initialized<br>and has been secure-verified by the plugin for the server and is secure to manipulate<br>him 	| #getPlayer 	|
| UserPreJoinEvent 	            | This event is fired before the player joins the server, and before is even recognized as player<br>by the server 	| #getIp<br>#getAccountId<br>#getName 	|
| UserQuitEvent 	            | This event is fired when a player leaves the server, independent of the reason, if a player<br>is not longer in the server, this event will be fired 	| #getPlayer 	|
| UserUnHookEvent 	            | This event is fired when a player is unhooked from the plugin, but not necessarily because he<br>left the server 	| #getPlayer 	|
