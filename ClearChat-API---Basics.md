# ClearChat API - Basics

## Importing the plugin

We need to start by importing ClearChat 3.0 into your plugin.

1. Download ClearChat - https://www.spigotmc.org/resources/clearchat-2-0-10-000-downloads.3031/

2. Now import it from your IDE
  - Eclipse: `Right click on your project > Click on "Properties" > Click on the tab called "Java Build Path" > Click "Add External Jars..." > Find the jar file you downloaded and click "Open".`

3. Get an instance of the API
   - On the top of your main class add `public CCAPI ccApi = null;`
   - In the onEnable( ) method add:

     ```
		if(Bukkit.getPluginManager().getPlugin("ClearChat").isEnabled()){
			api = ClearChat.getApi(plugin);
		}else{
			Bukkit.getPluginManager().disablePlugin(plugin);
		}
     ```
   - That's it, you have imported it your plugin!
     * I would recommend to add ``softdepend `` or ``depend`` to the "plugin.yml"

## Using the api

- You can use the api to clear the global or a players chat. It can also toggle mute of the globall or personal chat.

## Example usage:

 ```
	@EventHandler
	public void onChat(AsyncPlayerChatEvent e){
		// This is just a example. If you are making a swear plugin it's better just to cancel the event.
		if(e.getMessage().contains("BAD WORD")) {
			api.clearChatGlobal(100, "A Player said a bad word!");
		}
	}	
 ```

#More infomation coming soon!
