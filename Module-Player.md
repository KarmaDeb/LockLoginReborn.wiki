LockLoginAPI doesn't have a "Player" object, but a ModulePlayer you can interact with.

## What is a ModulePlayer

ModulePlayer is an object that allows you to retrieve player info from a LockLogin module, without using bukkit/velocity/bungeecord API.

ModulePlayer allows you to:

- Retrieve player name
- Retrieve player UUID
- Retrieve player LockLogin session
- Retrieve player LockLogin account
- Retrieve player IP address
- Retrieve player bukkit/velocity/bungeecord player object
- Retrieve a player object of bukkit/velocity/bungeecord API ( as object )
- Retrieve if the player is playing in the server
- Send a message to the player
- Send an actionbar to the player
- Send a title/subtitle to the player
- Send a kick request for the player
- Send a login request for the player
- Send an unlogin request for the player

### LockLogin session
##

By default, LockLogin provides a session manager ( which can be changed by any module ).

### But what does that session do?

LockLogin session manages if the player:
- Is logged
- Is temp-logged
  - 2FA logged
  - Pin logged
- Is captcha logged
- Is Bungee/Velocity verified ( BungeeHack protection )
- Retrieve player captcha

Also, allows you to manage:
- Player login status
- Player temp-login status
  - 2FA login
  - Pin login
- Player captcha login status
- Bungee/Velocity verification status ( BungeeHack protection )


```java
public void onJoin(UserPostJoinEvent e) {
    ModulePlayer player = e.getPlayer();
    ClientSession session = player.getSession();

    session.setCaptchaLogged(true);
    player.sendActionBar("&aWelcome &7" + player.getName());
}
```

### LockLogin account
##

LockLogin account allows you to manage the player account

- Player stored name
- Player stored UUID
- Player password
- Player 2FA token
- Player pin
- Player account creation date
- Retrieve if player is registered
- Retrieve if player has 2fa
- Retrieve if player has pin

```java
public void onJoin(UserPostJoinEvent e) {
    ModulePlayer player = e.getPlayer();
    ClientSession session = player.getSession();
    AccountManager account = player.getAccount();

    session.setCaptchaLogged(true);
    if (account.isRegistered()) {
        player.sendActionBar("&aWelcome &7" + player.getName());
    } else {
        player.sendActionBar("&bHi &7" + player.getName() + "&b. Welcome to MyServer!");
    }
}
```