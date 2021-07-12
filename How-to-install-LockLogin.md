# How to install the plugin?

Installing LockLogin is really easy, specially for bungee/velocity in comparation with other plugins;

## In single environment ( bukkit, spigot, paper... )

1. Download [latest LockLogin release](https://locklogin.eu/download/?channel=release), but you can also choose between
    - [Legacy release](https://locklogin.eu/download/?channel=legacy)
    - [Release candidate](https://locklogin.eu/download/?channel=rc)
    - [Snapshot release](https://locklogin.eu/download/?channel=snapshot)<br>
    **READ THIS**: I only recommend using latest release or release candidate, as snapshot builds are specially for beta testers, and legacy releases are not longer supported

2. Put the downloaded jar in your plugins folder
3. Start your server

## In multiple enviroment ( bungee, velocity... )

1. Download [latest LockLogin release](https://locklogin.eu/download/?channel=release), but you can also choose between
    - [Legacy release](https://locklogin.eu/download/?channel=legacy)
    - [Release candidate](https://locklogin.eu/download/?channel=rc)
    - [Snapshot release](https://locklogin.eu/download/?channel=snapshot)<br>
    **READ THIS**: I only recommend using latest release or release candidate, as snapshot builds are specially for beta testers, and legacy releases are not longer supported

2. Put the downloaded jar in your **PROXY** plugins folder, **AND IN ALL YOUR SINGLE ENVIROMENT SERVERS PLUGINS FOLDER**
3. Start your proxy and servers

## In multiple enviroment, with multiple proxies

1. Download [latest LockLogin release](https://locklogin.eu/download/?channel=release), but you can also choose between
    - [Legacy release](https://locklogin.eu/download/?channel=legacy)
    - [Release candidate](https://locklogin.eu/download/?channel=rc)
    - [Snapshot release](https://locklogin.eu/download/?channel=snapshot)<br>
    **READ THIS**: I only recommend using latest release or release candidate, as snapshot builds are specially for beta testers, and legacy releases are not longer supported

2. Put the downloaded jar in all your **PROXY** plugins folder, **AND IN ALL YOUR SINGLE ENVIROMENT SERVERS PLUGINS FOLDER**
3. Start all your proxies
4. Stop all your proxies
5. For each proxy, open: (plugins/LockLogin/proxy.yml), which will look like this:
```yaml
###########################################################
#                                                         #
#   LockLogin source is a plugin under GSA GPL license    #
#           https://karmaconfigs.ml/license               #
#                                                         #
#                                                         #
#                   This configuration                    #
#              file manages multi-bungee and              #
#           auth/lobby servers configuration...           #
#                                                         #
###########################################################

#Manage LockLogin proxy options
#
# MultiBungee -> Enables multiple bungeecord support
# AuthServers -> Allows LockLogin to send players to auth-lobby or main-lobby
#                depending on their session status
Options:
  MultiBungee: false
  SendToServers: true

#This must be the same for all
#the proxy instances! You can write here
#whatever you want. BUT MUST BE THE SAME
#AS YOUR OTHER PROXY.YML CONFIGURATION FILES
ProxyKey: '3Yue6R62HtujYQFn9q2KjcKo5vPz2Fbe'

#This is the time the plugin will check
#for the server if is alive, this is useful
#to invalidate temporal keys and avoid ghost servers
ServerLifeCheck: 5

#PLEASE DO NOT MODIFY THIS, THIS IS
#YOUR UNIQUE BUNGEECORD PROXY ID
#AND THIS WILL BE USED FOR MULTI-BUNGEE
#IF ENABLED
ID: '1ebfbb04-12b7-4362-afd3-306f8638c35b'

#Manage which servers will use LockLogin
# This works like server-priority of bungee's configuration,
# the plugin will try with the first, if fail with the second
# and like that until the list ends or the player-server-send is success.
#
# To use all the servers you can use '*' or add all of them manually
Servers:
  Lobby:
  - 'lobby'
  Auth:
  - 'auth'
```
6. Edit ProxyKey and make it match with all your proxies proxy.yml configuration
7. Start your proxies and servers

# Installing modules
LockLogin API works a bit different in comparation from other plugins. To enforce the security between the plugin and the server, LockLogin API must be accessed trough a LockLogin module plugin

A LockLogin module plugin, is a plugin, but for LockLogin, being able to add functionalities to it.

The installation process for modules is the same on all platforms, and it's relative easy.
Just drag and drop the module jar file into plugins/LockLogin/plugin/modules 