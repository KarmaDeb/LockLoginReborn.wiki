LockLogin reborn changed some commands from version 1.1.0.9<br>
There's a list of commands with their description, permission and default options<br>

| Command                   | Description                                       | Permission                                                              | Default | 
|-                          |-                                                  |-                                                                        |-        | 
| /locklogin reload         | Reloads the plugin                                | locklogin.reload<br>locklogin.reload.config<br>locklogin.reload.messages| NO      |
| /locklogin modules reload | Reloads a module                                  | locklogin.module.reload                                                 | NO      |
| /locklogin modules load   | Load a module                                     | locklogin.module<br>locklogin.module.load                               | NO      |
| /locklogin modules unload | Unloads a module                                  | locklogin.module<br>locklogin.modules.unload                            | NO      |
| /locklogin modules list   | List all the loaded modules                       | locklogin.module<br>locklogin.module.list                               | NO      |
| /locklogin applyupdates   | Applies auto updater LockLogin jar                | locklogin.updater<br>locklogin.updater.apply                            | NO      |
| /locklogin version        | Shows plugin current and latest version           | locklogin.updater<br>locklogin.updater.version                          | OP      |
| /locklogin changelog      | Shows plugin last version changelog               | locklogin.updater<br>locklogin.updater.changelog                        | OP      |
| /locklogin check          | Forces new version check on the plugin            | locklogin.updater<br>locklogin.updater.check                            | NO      |
| /locklogin log            | Upload the plugin log to a web source             | locklogin.web<br>locklogin.web.log                                      | NO      |
| /setloginspawn            | Sets the plugin spawn                             | locklogin.location<br>locklogin.location.spawn                          | NO      |
| /lastloc                  | Manage last locations                             | locklogin.location<br>locklogin.location.client                         | NO      |
| /playerinfo               | Get player info                                   | locklogin.info<br>locklogin.info.request                                | NO      |
| /account change           | Change the current password                       | | YES |
| /account alts             | Get possible player alts                          | locklogin.info<br>locklogin.info.alt                                    | NO      |
| /account close            | Logs out a player                                 | locklogin.account<br>locklogin.account.close                            | NO      |
| /account remove           | Removes a player account                          | locklogin.account<br>locklogin.account.remove                           | NO      |
| /account unlock           | Unlocks an account after removing it              | locklogin.account<br>locklogin.account.unlock                           | NO      |
| /alias                    | Manage plugin aliases for info cmd                | locklogin.alias                                                         | NO      |
| /weblogin sync            | Synchronizes web data with local data             | locklogin.web<br>locklogin.web.sync                                     | NO      |
| /weblogin remove          | Remove the current session and generate a new one | locklogin.web<br>locklogin.web.remove                                   | NO      |
| /weblogin run             | Fetch the changes made on the task ID             | locklogin.web<br>locklogin.web.execute                                  | NO      |

| When                                                                               | Permission                                        | Default |
|-                                                                                   |-                                                  |-        |
| User joins the server and the plugin thinks he may have an alt                     | locklogin.info.alt<br>locklogin.info.alt.alert    | NO      |
| You want an user have 2fa always enabled                                           | locklogin.forcefa                                 | OP      |