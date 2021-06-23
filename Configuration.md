Even though the configuration has comments to help you out to understand what 'that' thing does, There's a wiki of the configuration to help you understand it a bit more.

The default configuration looks like that:
```yaml
###########################################################
#                                                         #
#   LockLogin source is a plugin under GSA GPL license    #
#             https://locklogin.eu/license                #
#                                                         #
#                                                         #
#                   For more help                         #
#             go to: https://rb.gy/jlmjah                 #
#                                                         #
###########################################################

#This is used by 2fa
#and some plugin messages
ServerName: ""

#Registration options
# Boss -> Shows a boss bar which health and color
#         depends on the remaining time ( bar color requires
#         MC 1.9+ )
# Blind -> Applies a blind potion
#          effect when the player
#          joins if he's not registered
#
# Nausea -> Applies a confusion effect
#           when the player joins if he's
#           not registered, util for anarchy
#           servers
#
# TimeOut -> The maximum time the player has
#            to perform the register
#
# Max -> The maximum amount of accounts allowed
#        TO REGISTER per IP
Register:
  Boss: true
  Blind: false
  Nausea: false
  TimeOut: 60
  Max: 2

#Login options
# Boss -> Shows a boss bar which health and color
#         depends on the remaining time ( bar color requires
#         MC 1.9+ )
# Blind -> Applies a blind potion
#          effect when the player
#          joins if he's not logged in
#
# Nausea -> Applies a confusion effect
#           when the player joins if he's
#           not logged in, util for anarchy
#           servers
#
# TimeOut -> The maximum time the player has
#            to perform the login
#
# MaxTries -> The maximum amount of password tries
#             the player has before getting kicked
Login:
  Boss: true
  Blind: true
  Nausea: true
  TimeOut: 30
  MaxTries: 5

#Toggle plugin sessions system.
#
# Time -> The time (in minutes) an account
#         will be valid ( 0 = 59 seconds )
#
#   The maximum amount of a session life
#   time is 30 minutes
#This requires the player to have a
#valid LockLogin pin configured, otherwise
#it won't work
Sessions:
  Enabled: false
  Time: 5

#Hide non logged players from
#logged ones and logged players from
#non logged.
HideNonLogged: false

#Login/Register messages in chat
#interval, minimum is 5, maximum is
#the specified in Login/Register section
#( TimeOut time )
MessagesInterval:
  Registration: 5
  Logging: 5

#Captcha options
# Available options:
#
# Difficulty -> Captcha difficulty settings
#   Length -> Captcha code length ( min is 8, max is 16 )
#   Letters -> Include letters in the captcha
#   Strikethrough -> Strikethrough captcha settings
#     Enabled -> Enable strikethrough feature
#     Random -> Randomize the characters with strikethrough
#             effect
Captcha:
  Enabled: true
  Difficulty:
    Length: 8
    Letters: true
  Strikethrough:
    Enabled: true
    Random: true

#Encryption configuration
# Available types:
# "SHA512"
# "SHA256"
# "BCrypt"
# "Argon2i"
# "Argon2id"
Encryption:
  Passwords: "SHA512"
  Pins: "SHA512"

#Block login/register attempt when the
#client has an insecure password, while
#login process, the player account will be
#unregistered ( only password ).
#
#While this in false, only a warning will be
#set to the client telling him his password
#is not safe
BlockUnsafePasswords: true

#BurteForce options
# Tries -> The maximum amount of tries
#          the IP has to login per connection
#          (Per connection = Respecting Login's MaxTries)
#
# BlockTime -> The time (in minutes) the IP will
#              be blocked if tries get to 0
BruteForce:
  Tries: 3
  BlockTime: 30

#AntiBot is a feature that
#will try to keep bots away
#from your server by just checking
#if the connecting player has pinged
#the server (bots doesn't ping servers)
AntiBot: true

#AllowSameIP is a feature that will
#allow a player that is already connected
#to join the server if his IP is the same
#that the one is already connected.
#By enabling this the player will still have
#to login
AllowSameIp: true

#Enable pin feature (This is not 2FA)
#LockLogin pin or LockLogin Pinner is
#an extra pin feature that adds an extra
#security layer to your players accounts
Pin: true

#Enable 2FA feature (using Google Authenticator)
#This adds and extra security layer to your
#players account, but since due Spigot API is
#bypasseable, you should enable PIN feature
2FA: true

#Updater options
# Channel -> Update system channel;
#            Available channels:
#            - RELEASE
#            - RC | RELEASECANDIDATE | RELEASE_CANDIDATE
#            - SNAPSHOT
#
# Check -> Enable the update checker
#          if disabled, an unique check
#          will be performed on each server
#          start
#
# CheckTime -> The time (in minutes) before each
#              update check, the minimum is 5 and
#              the maximum is 86400 (1 day)
Updater:
  Channel: "RELEASE"
  Check: true
  CheckTime: 10

#Spawn options
# Manage -> Allow LockLogin to manage
#           on-join spawn. To set the
#           spawn you must use /setloginspawn
# TakeBack -> Teleport the player back to his
#             latest location after logging in
Spawn:
  Manage: false
  TakeBack: false

#Enable clear chat feature, this
#option will clear ONLY CONNECTED
#PLAYER chat, there won't be a change
#for other players
ClearChat: false

#The maximum amount of accounts allowed
#TO BE IN THE SERVER per IP
AccountsPerIp: 2

#Toggle LockLogin name verifier when
#a player joins the server, using
#mojang's name rules:
#4 chars min, 16 max, only "_" allowed
CheckNames: true

#Plugin language
Lang: en_EN

#Module commands prefix
ModulePrefix: "$"
```

| Option 	| Description 	|
|-	|-	|
| ServerName 	| The 'ServerName' option is used by some messages and will be used by the plugin when an action is performed from console. For example, when deleting a client account, the client will see how removed his account, in case the console did, the user will see the 'ServerName' value, instead of SERVER or CONSOLE. 	|
| Register\|Login:Boss 	| This will toggle the boss bar for non authenticated players. When true a boss bar will be shown to the player, telling him how much time he has to authenticate, the boss bar health is relative to the time the player has. 	|
| Register\|Login:Blind 	| When true, a blind effect will be applied to the player 	|
| Register\|Login:Nausea 	| When true, a nausea effect will be applied to the player ( not so effective when blind is disabled ) 	|
| Register\|Login:TimeOut 	| This will specify how much time the player has to login or register, when the time reachs 0, the player will be kicked 	|
| Register:Max 	| The maximum number of accounts that can be per IP, I recommend to leave this in 0, and manage manually these type of things, as there's a chance a player someday receives an IP that has been used before by other player. See [commands and permissions](https://github.com/KarmaConfigs/LockLoginReborn/wiki/Commands-and-permissions) to view the command to lookup a player alt accounts. 	|
| Login:MaxTries 	| The maximum amount of tries a player has to try to login before getting kicked for incorrect password 	|
| Sessions:Enabled 	| Enable the possibility for the user to enable persistent session on his account. See [commands and permissions](https://github.com/KarmaConfigs/LockLoginReborn/wiki/Commands-and-permissions) to view the command that allows the player to do that. 	|
| Sessions:Time 	| The sessions life time ( in minutes ) 	|
| HideNonLogged 	| Experimental feature ( not recommended to enable ). This will hide a non-authenticated player from all the authenticated players and the other non authenticated players, and will also hide all the players from the non-authenticated player. 	|
| MessageInterval:Registration 	| The interval ( in seconds ) the register message will be sent ( must be minor to the Register:TimeOut value ) 	|
| MessageInterval:Logging 	| The interval ( in seconds ) the login message will be sent ( must be minor to the Login:TimeOut value ) 	|
| Captcha:Enabled 	| Enable or disable the captcha feature, I recommend this for servers who receive constantly bot attacks, LockLogin won't create the player account until the player has verified his captcha. 	|
| Captcha:Difficulty:Length 	| The captcha code length 	|
| Captcha:Difficulty:Letters 	| Include letters into the captcha, instead of generating an only-numbers captcha code 	|
| Captcha:Strikethrough:Enabled 	| Apply a strikethrough effect to the captcha code, to make it difficult to read 	|
| Captcha:Strikethrough:Random 	| Apply the strikethrough effect to random letters/numbers, instead of all the captcha code, believe it or not, while this option is true the captcha is more difficult 	|
| Encryption:Passwords 	| This will tell the plugin which one of the supported algorithms to use when hashing a password, the plugin will update the player password hash automatically everytime this option is changed 	|
| Encryption:Pins 	| This will tell the plugin which one of the supported algorithms to use when hashing a pin, or 2fa scratch codes 	|
| BlockUnsafePasswords 	| While this in true, when a player tries to register or login using an insecure password acording to the plugin, he will be required to set the password again, or his registration will not be valid and he will have to register again. 	|
| BruteForce:Tries 	| The maximum amount of fails a player can commit for invalid password login kick before being banned by LockLogin temporally. 	|
| BruteForce:BlockTime 	| The ban time ( in minutes ) 	|
| AntiBot 	| Enables the plugin's anti-bot system, even though it's smart, assigning a single ip to a name, this is very simple and shouldn't be used as a trusted one. 	|
| AllowSameIp 	| This will tell the plugin how to react when a player joins the server, but he's already in the server. The plugin will deny the connection, but if this option is true, and the player who's trying to join has the same IP that the one who is in the server, the player session will be invalidated and the connection will be allowed. 	|
| Pin 	| Enable the pin system globally 	|
| 2FA 	| Enable the 2FA system globally [click here for more info](https://www.youtube.com/watch?v=zcLxFQgCrnU) 	|
| Updater:Channel 	| The update channel the plugin will use when searching for updates, the available channels are: SNAPSHOT -> RC \| RELEASE_CANDIDATE -> RELEASE 	|
| Updater:Check 	| Toggle the constant update check of the plugin, when false, the version check will be only performed when the plugin starts. 	|
| Updater:CheckTime 	| The version check interval ( in minutes ) 	|
| Spawn:Manage 	| Allows the plugin to send the player to a defined location when he joins. See [commands and permissions](https://github.com/KarmaConfigs/LockLoginReborn/wiki/Commands-and-permissions) to see how to set the spawn location. 	|
| Spawn:TakeBack 	| Sends the player to his last location after logging in or register. 	|
| ClearChat 	| Clear the player chat when he joins the server. 	|
| AccountsPerIp 	| ( THIS IS NOT THE SAME AS Register:Max ) This will limit the amount of users with a same IP that can be in the server at the same time, for example: 2 players with the same IP, if this setting is set to 1, only one of these players will be able to join. 	|
| CheckNames 	| Check the player names, respecting mojang's name criterial. ( 3-16 characters, only _ as special character allowed ) 	|
| Lang 	| Sets the plugin language, the current available official language ( doesn't need to download community language ) are: English, Spanish, French, German  The country code can be also used as the language ( Lang: en_EN; Lang: es_ES... ), you can find or create community languages [here](). To tell the plugin to use a community language, you must type the file name completely, for example community_enchantingTable.yml, would be Lang: community_enchantingTable 	|
| ModulePrefix 	| This will set the modules command prefix, by default it's $ ( for example: $helpme ) 	|