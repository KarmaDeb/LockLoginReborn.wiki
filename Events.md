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
# Registering an event listener
You can also listen to other LockLogin events or module events by creating an EventListener

```java
public class JoinListener implements EventListener {

    private final static Map<String, BPremiumUtils> utilMap = new HashMap<>();

    @ModuleEventHandler(priority = ModuleEventHandler.Priority.LAST)
    public void onJoin(UserPreJoinEvent e){
        ModulePlayer player = e.getPlayer();
        MyConfigurationObject configuration = new MyConfigurationObject();
        if (configuration.hasFastLogin(player.getUUID())) {
            ClientFastAuthEvent event = new ClientFastAuthEvent(e, player);
            ModulePlugin.callEvent(event);

            if (!event.isHandled()) {
               player.requestLogin();
            }
        }
    }
}
```

### After creating the EventListener

```java
public class Main extends PluginModule {

    /**
     * On module enable logic
     */
    @Override
    public void enable() {
        getPlugin().registerListener(new JoinListener());
    }

    /**
     * On module disable logic
     */
    @Override
    public void disable() {
        getPlugin().unregisterListener(new JoinListener());
    }
}
```

# Default events

The plugin events are divided in 3 categories:
- plugin
- server
- user

Each category contains what it's name says, plugin and user related events.
# Plugin events
| Event 	| Description 	| Methods 	|
|-	|-	|-	|
| MigrationRequestEvent 	| This event is fired when the plugin<br>starts to migrate an account from an<br>AccountManager to another one 	| #getSource<br>#getTarget 	|
| ModuleStatusChangeEvent 	| This event is fired when a module changes<br>his status to loaded or unloaded 	| #getStatus<br>#getModule<br>#getLoader 	|
| PluginIpValidationEvent       | This event is fired when the plugin validates the IP in these cases:<br>- The IP pinged server<br>- The IP is valid<br>- The IP is not from a known proxy | #setHandled(PluginModule, ValidationResult, Boolean, String)<br>#getHandleOwner<br>#getProcess<br>#getResult
| PluginProcessCommandEvent 	| This event is fired when the plugin process<br>a module command 	| #getArgument<br>#getParameters<br>#getSender 	|
| PluginStatusChangeEvent 	| This event is fired when the plugin changes<br>his status to loaded, unloaded, reload_start,<br>reload_end or update_start, update_end 	| #getStatus 	|
| UpdateRequestEvent 	| This event is fired when the plugin requests<br>to update himself 	| #getSender<br>#canPerformUnsafeUpdate ( deprecated ) 	|

# Server events
| Event 	| Description 	| Methods 	|
|-	|-	|-	|
| ModuleServerMessageEvent      | This event (inherits from ServerSendMessageEvent) is fired when a module sends a message to the console | #setReplace(Integer, Object)<br>#addReplacement(Object)<br>#getModule<br>#getReplacesAmount<br>#getReplaces<br>#getReplace(Integer)<br>#setMessage(String)<br>#getMessage
| ServerSendMessageEvent        | This event is not fired as it's currently fired from an abstract object, but this event is fired when a module sender sends a message to the console | #setMessage(String)<br>#getMessage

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
| VelocityGameProfileEvent          | This event is fired only in Velocity, and its fired when Velocity requests the client game profile, containing UUID, Skin properties etc... | |

## Handeling events
When using the API, you may have noticed there're 3 extra methods, in all the event objects, which are

```java
Event.isHandleable() //Returns if the event can be handled
Event.isHandled() //Returns if the event is handled
Event.getHandleReason() // Returns the event handle reason
Event.setHandled(Boolean, String) // Set the event handle status and reason
Event.getEvent() // Get the event parent event, this can be another LockLogin event, bukkit event, bungee event or even velocity event
```

### What is handling an event in LockLogin
Handling an event in LockLogin means you have taken the event and you've done some action on it or some of its recipients.

For example, UserJoinEvent. By handling this event, the client would be kicked with the handle reason. Why? Handling an event, is like stoping it for keep going, and stoping join event, means stop client connection request.

But not all events can be handled, there's a list of which events can be handled.

| Plugin events 	        |               |  Server events           |            | Client events              |            |
|-                              |-              |-                         |-           |-                           |-           |
| MigrationRequestEvent         | ❌           | ModuleServerMessageEvent | ✅         | AccountCloseEvent           | ❌        |
| ModuleStatusChangeEvent       | ❌           | ServerSendMessageEvent   | ✅         | AccountCreatedEvent         | ❌        |
| PluginIpValidationEvent       | ✅           |                          | ❓          | AccountRemovedEvent         | ❌        | 
| PluginProcessCommandEvent     | ✅           |                          | ❓          | SessionInitializationEvent  | ❌        |
| PluginStatusChangeEvent       | ❌           |                          | ❓          | UserAuthenticateEvent       | ❌        |
| UpdateRequestEvent            | ❌           |                          | ❓          | UserHookEvent               | ❌        |
|                               | ❓            |                          | ❓          | UserJoinEvent               | ✅        |
|                               | ❓            |                          | ❓          | UserPostJoinEvent           | ✅        |
|                               | ❓            |                          | ❓          | UserPreJoinEvent            | ✅        |
|                               | ❓            |                          | ❓          | UserQuitEvent               | ❌        |
|                               | ❓            |                          | ❓          | UserUnHookEvent             | ❌        |
|                               | ❓            |                          | ❓          | VelocityGameProfileEvent    | ❌        |