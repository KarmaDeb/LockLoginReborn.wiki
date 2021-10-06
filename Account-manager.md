You can create your own account manager or interact with the current one, using just the LockLogin API

# Creating own account manager

First, create a class that extends AccountManager, for correct work reasons, you must provide 3 constructors and **should** provive another one, which is optional but highly recommended

This is just an example, you don't need to make use of KarmaYamlManager or even use files, you could use json, mysql or anything meanwhile it extends AccountManager
```java
public final class MyAccountManager extends AccountManager {

    //When creating a module you must use KarmaAPI
    private final KarmaYamlManager account;
    private final File file;

    //Required constructor
    public AccountManager() {
        account = null;
        file = null;
    }

    /*
    * Required constructor
    *
    * LockLoginAPI is compatible with bukkit/bungee/velocity API, you can use it
    * in your modules
    */
    public AccountManager({OfflinePlayer-ProxyPlayer-[Velocity]Player} player) {
        account = /*module object*/.loadFile(player.getUniqueId().toString().replace("-", ""), "accounts");
        file = (File) account.getSourceRoot().getSource();
    }

    //Required constructor
    public AccountManager(AccountID id) {
        account = /*module object*/.loadFile(id.getId().replace("-", ""), "accounts");
        file = (File) account.getSourceRoot().getSource();
    }

    //Recommended constructor
    public AccountManager(File file) {
        account = new KarmaYamlManager(file);
        this.file = file;
    }

    /**
     * Check if the file exists
     *
     * @return if the file exists
     */
    public boolean exists() {
        
    }

    /**
     * Tries to create the account
     *
     * @return if the account could be created
     */
    public boolean create() {
       
    }

    /**
     * Tries to remove the account
     *
     * @param issuer the account removal issuer
     * @return if the account could be removed
     */
    public boolean remove(final String issuer) {
        
    }

    /**
     * Save the account id
     *
     * @param id the account id
     */
    public void saveUUID(final AccountID id) {
        
    }

    /**
     * Save the account 2FA status
     *
     * @param status the account 2FA status
     */
    public void set2FA(final boolean status) {
        
    }

    /**
     * Import the values from the specified account manager
     *
     * @param account the account
     */
    protected void importFrom(final AccountManager account) {
        
    }

    /**
     * Get the account id
     *
     * @return the account id
     */
    public AccountID getUUID() {
        
    }

    /**
     * Get the account name
     *
     * @return the account name
     */
    public String getName() {
        
    }

    /**
     * Save the account name
     *
     * @param name the account name
     */
    public void setName(final String name) {
        
    }

    /**
     * Save the account password
     *
     * @param password the account password
     */
    public void setPassword(final String password) {
        
    }

    /**
     * Save the account password unsafely
     *
     * @param password the account password
     */
    public void setUnsafePassword(final String password) {
        
    }

    /**
     * Get the account password
     *
     * @return the account password
     */
    public String getPassword() {
        
    }

    /**
     * Get if the account is registered
     *
     * @return if the account is registered
     */
    public boolean isRegistered() {
        
    }

    /**
     * Save the account google auth token
     *
     * @param token the account google auth
     *              token
     */
    public void setGAuth(final String token) {
        
    }

    /**
     * Save the account unsafe google auth token
     *
     * @param token the account google auth token
     */
    public void setUnsafeGAuth(final String token) {
        
    }

    /**
     * Get the account google auth token
     *
     * @return the account google auth
     * token
     */
    public String getGAuth() {
        
    }

    /**
     * Save the account pin
     *
     * @param pin the account pin
     */
    public void setPin(final String pin) {
        
    }

    /**
     * Save the account unsafe pin
     *
     * @param pin the account pin
     */
    public void setUnsafePin(final String pin) {
        
    }

    /**
     * Get the account pin
     *
     * @return the account pin
     */
    public String getPin() {
        
    }

    /**
     * Get if the account has pin
     *
     * @return if the account has pin
     */
    public boolean hasPin() {
        
    }

    /**
     * Check if the account has 2FA
     *
     * @return if the account has 2FA
     */
    public boolean has2FA() {
        
    }

    /**
     * Get the account creation time
     *
     * @return the account created time
     */
    public Instant getCreationTime() {
        
    }

    /**
     * Get a list of accounts
     *
     * @return a list of all the
     * available accounts
     */
    public Set<AccountManager> getAccounts() {
        Set<AccountManager> managers = new HashSet<>();

        Path accounts = /*module object*/.getDataPath().resolve("accounts");
        Files.list(accounts).forEach(file -> managers.add(new MyAccountManager(file.toFile())));

        return managers;
    }
}
```

### After creating the account manager

You must register that account manager as the current account system provider

```java
public class Main extends PluginModule {

    /**
     * On module enable logic
     */
    @Override
    public void enable() {
        CurrentPlatform.setAccountsManager(MyAccountManager.class);
    }

    /**
     * On module disable logic
     */
    @Override
    public void disable() {
        AccountManager default = CurrentPlatform.getDefaultAccountManager(new Class[0]);
        CurrentPlatform.setAccountsManager(default.getClass());
    }
}
```

# Interacting with the current account manager

You can interact with the current account manager by retrieving it from a player, or using CurrentPlatform provided by LockLogin

## By player
```java
public AccountManager retrieve(final UUID id) {
    ModulePlayer player = CurrentPlatform.getServer().getPlayer(id);
    return player.getAccount();
}

public AccountManager retrieve(final String name) {
    ModulePlayer player = CurrentPlatform.getServer().getPlayer(name);
    return player.getAccount();
}
```

## By CurrentPlatform
```java
public AccountManager retrieve(final UUID id) {
    AccountManager manager = CurrentPlatform.getAccountManager(new Class[]{AccountID.class}, AccountId.fromUUID(id));
}

public AccountManager retrieve(final String name) {
    AccountManager invalid = CurrentPlatform.getAccountManager(new Class[0]);
    for (AccountManager manager : invalid.getAccounts()) {
        if (manager.getName().equalsIgnoreCase(name)) {
            return manager;
        }
    }
    
    return null;
}
```