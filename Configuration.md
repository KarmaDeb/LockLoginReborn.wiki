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
#             go to: https://rb.gy/simfd2                 #
#                                                         #
###########################################################

#This is used by 2fa
#and some plugin messages
ServerName: ""

#While true, if your server is in bungeecord
#mode. The server MOTD will be replaced with
#This server is being protected by LockLogin
#and/or while is being started, the motd will
#be replaced with:
#
#LockLogin | Starting server
BungeeMotd: true

#This is used by LockLogin panel to
#make sure the communication gets at least
#encrypted
PanelKey: ""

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

#Toggle plugin IP health check
# While enabled, the plugin will
# reject incoming connections of
# IPS with these conditions:
#
# - Is null or invalid
# - Is in the plugin's proxy list
# - Can't be resolved by the server
IpHealthCheck: true

#Validate UUIDs by generating them
#depending on the server context
#(online mode or offline mode)
#This prevents an attacker from joining
#with an spoofed UUID
UUIDValidator: true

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
# "AuthMeSHA"
#
# Encrypt: will encrypt the
# passwords in Base64
#
# VirtualID: Hash the password with a
# virtual ID to protect the player accounts
# to brute force attacks if your user database
# gets leaked
Encryption:
  Passwords: "SHA512"
  Pins: "SHA512"
  Encrypt: true
  VirtualID: false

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
#For help while using/scanning 2FA QR codes
#check these video
#
#https://www.youtube.com/watch?v=zcLxFQgCrnU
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
# SpawnDistance -> The minimum distance required
#                  from spawn to store the last
#                  player location
Spawn:
  Manage: false
  TakeBack: false
  SpawnDistance: 30

#Enable clear chat feature, this
#option will clear ONLY CONNECTED
#PLAYER chat, there won't be a change
#for other players
ClearChat: false

#Toggle LockLogin name verifier when
#a player joins the server, using
#mojang's name rules:
#4 chars min, 16 max, only "_" allowed
CheckNames: true

#Toggle LockLogin similar name checker.
#While this option is true, if a player
#called someone joins the server, another
#player won't be able to join as SomeOne,
#soMeoNe and so on until the original
#someone removes his account completely.
EnforceNameCheck: false

#Define the name check mode
#
# 1:
#   - The name contains letters and numbers
#   - The name is over 3 and under 16 characters
#   - Only _ as special character
#   - UTF-8 characters allowed
#
# 2:
#   - The name contains letters and numbers
#   - The name is over 3 and under 16 characters
#   - Only _ as special character
#   - UTF-8 characters not allowed ( only ASCII )
NameCheckProtocol: 2

#Plugin language
#
# Available languages are:
# English ( en_EN | English )
# Spanish ( es_ES | Spanish )
# French ( fr_FR | French )
# Simplified Chinese ( zh_CN | Chinese simplified | Simplified chinese )
# being english by default
Lang: en_EN

#Module commands prefix
ModulePrefix: "$"
```

| Option 	| Description 	| Default |
|-	|-	| - |
| ServerName 	| The 'ServerName' option is used by some messages and will be used by the plugin when an action is performed from console. For example, when deleting a client account, the client will see how removed his account, in case the console did, the user will see the 'ServerName' value, instead of SERVER or CONSOLE. 	| _undefined_ `text` |
| BungeeMotd    | BungeeMotd manages if the plugin changes the MOTD and how. For example, if this option is enabled and the plugin is starting, MOTD will be replaced with a message like "The server is starting". Or if the server is in BungeeCord mode and someone pings directly the server, the MOTD will be replaced with "This server is being protected by LockLogin | Enabled `true/false` |
| PanelKey      | The panel key is a non-integrated option that manages the panel connection key for the LockLogin web. In a future, LockLogin will be able to be managed from a web panel so server owners can manage the player accounts in a really easy way | _undefined_ `text` |
| Register\|Login:Boss 	| This will toggle the boss bar for non authenticated players. When true a boss bar will be shown to the player, telling him how much time he has to authenticate, the boss bar health is relative to the time the player has. 	| Enabled `true/false` |
| Register\|Login:Blind 	| When true, a blind effect will be applied to the player 	| Disabled `true/false` |
| Register\|Login:Nausea 	| When true, a nausea effect will be applied to the player ( not so effective when blind is disabled ) 	| Disabled `true/false` |
| Register\|Login:TimeOut 	| This will specify how much time the player has to login or register, when the time reachs 0, the player will be kicked 	| 60 `seconds` |
| Register:Max 	| The maximum number of accounts that can be per IP, I recommend to leave this in 0, and manage manually these type of things, as there's a chance a player someday receives an IP that has been used before by other player. See [commands and permissions](https://github.com/KarmaConfigs/LockLoginReborn/wiki/Commands-and-permissions) to view the command to lookup a player alt accounts. 	| 2 `accounts` |
| Login:MaxTries 	| The maximum amount of tries a player has to try to login before getting kicked for incorrect password 	| 5 `seconds` |
| Sessions:Enabled 	| Enable the possibility for the user to enable persistent session on his account. See [commands and permissions](https://github.com/KarmaConfigs/LockLoginReborn/wiki/Commands-and-permissions) to view the command that allows the player to do that. 	| Disabled |
| Sessions:Time 	| The sessions life time ( in minutes ) 	| 5 `minutes` |
| IpHealthCheck         | This option manages if the plugin should scan player IPs to ensure if they are proxied or not and if they are server safe as minecraft nor spigot does that by default | Enabled `true/false` |
| UUIDValidator         | This option manages if the plugin should scan player UUIDs. This is a method to block UUID spoofers and avoid your server to be hacked | Enabled `true/false` |
| HideNonLogged 	| Experimental feature ( not recommended to enable ). This will hide a non-authenticated player from all the authenticated players and the other non authenticated players, and will also hide all the players from the non-authenticated player. 	| Disabled `true/false` |
| MessageInterval:Registration 	| The interval ( in seconds ) the register message will be sent ( must be minor to the Register:TimeOut value ) 	| 5 `seconds` |
| MessageInterval:Logging 	| The interval ( in seconds ) the login message will be sent ( must be minor to the Login:TimeOut value ) 	| 5 `seconds` |
| Captcha:Enabled 	| Enable or disable the captcha feature, I recommend this for servers who receive constantly bot attacks, LockLogin won't create the player account until the player has verified his captcha. 	| Enabled `true/false` |
| Captcha:Difficulty:Length 	| The captcha code length 	| 8 `characters` |
| Captcha:Difficulty:Letters 	| Include letters into the captcha, instead of generating an only-numbers captcha code 	| Enabled `true/false` |
| Captcha:Strikethrough:Enabled 	| Apply a strikethrough effect to the captcha code, to make it difficult to read 	| Enabled `true/false` |
| Captcha:Strikethrough:Random 	| Apply the strikethrough effect to random letters/numbers, instead of all the captcha code, believe it or not, while this option is true the captcha is more difficult 	| Enabled `true/false` |
| Encryption:Passwords 	| This will tell the plugin which one of the supported algorithms to use when hashing a password, the plugin will update the player password hash automatically everytime this option is changed 	| SHA512 `text` |
| Encryption:Pins 	| This will tell the plugin which one of the supported algorithms to use when hashing a pin, or 2fa scratch codes 	| SHA512 `text` |
| Encryption:Encrypt    | This option manages if the plugin should encrypt passwords in base64 too. As base64 can be easily decrypted, this option is completely optional | Enabled `true/false` |
| Encryption:VirtualID  | This option is an anti-bruteforce option for your server. It will hash the passwords with a server-unique virtual ID, so if someone steals your player accounts, he won't be able to bruteforce them | Disabled `true/false` |
| BlockUnsafePasswords 	| While this in true, when a player tries to register or login using an insecure password acording to the plugin, he will be required to set the password again, or his registration will not be valid and he will have to register again. 	| Enabled `true/false` |
| BruteForce:Tries 	| The maximum amount of fails a player can commit for invalid password login kick before being banned by LockLogin temporally. 	| 3 `attempts` |
| BruteForce:BlockTime 	| The ban time ( in minutes ) 	| 30 `minutes` |
| AllowSameIp 	| This will tell the plugin how to react when a player joins the server, but he's already in the server. The plugin will deny the connection, but if this option is true, and the player who's trying to join has the same IP that the one who is in the server, the player session will be invalidated and the connection will be allowed. 	| Enabled `true/false` |
| Pin 	| Enable the pin system globally 	| Enabled `true/false` |
| 2FA 	| Enable the 2FA system globally [click here for more info](https://www.youtube.com/watch?v=zcLxFQgCrnU) 	| Enabled `true/false` |
| Updater:Channel 	| The update channel the plugin will use when searching for updates, the available channels are: SNAPSHOT -> RC \| RELEASE_CANDIDATE -> RELEASE 	| RELEASE `text`
| Updater:Check 	| Toggle the constant update check of the plugin, when false, the version check will be only performed when the plugin starts. 	| Enabled `true/false` |
| Updater:CheckTime 	| The version check interval ( in minutes ) 	| 10 `minutes` |
| Spawn:Manage 	| Allows the plugin to send the player to a defined location when he joins. See [commands and permissions](https://github.com/KarmaConfigs/LockLoginReborn/wiki/Commands-and-permissions) to see how to set the spawn location. 	| Disabled `true/false` |
| Spawn:TakeBack 	| Sends the player to his last location after logging in or register. 	| Disabled `true/false` |
| Spawn:SpawnDistance   | The distance between spawn point and player in where the player last location won't be stored | 30 `blocks` |
| ClearChat 	| Clear the player chat when he joins the server. 	| Disabled `true/false` |
| CheckNames 	| Check the player names, respecting mojang's name criterial. ( 3-16 characters, only _ as special character allowed ) 	| Enabled `true/false` |
| EnforceNameCheck | Makes the name checker also check if there's a player with a similar name already registered | Disabled `true/false` |
| NameCheckProtocol | The plugin uses internal protocols to perform the name check. This option forces the plugin to use one of them | 2 `number` |
| Lang 	| Sets the plugin language, the current available official language ( doesn't need to download community language ) are: English, Spanish, French, German  The country code can be also used as the language ( Lang: en_EN; Lang: es_ES... ). The community language file must start with messages_, for example messages_enchantingTable.yml, then in the configuration: Lang: 'enchantingTable' 	| en_EN `text`
| ModulePrefix 	| This will set the modules command prefix, by default it's $ ( for example: $helpme ) 	| $ `text`