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

##Full code:

```
package me.Phil14052.Codetest;

import me.phil14052.ClearChat3_0.ClearChat;
import me.phil14052.ClearChat3_0.API.CCAPI;

import org.bukkit.Bukkit;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.AsyncPlayerChatEvent;
import org.bukkit.plugin.java.JavaPlugin;

public class Codetest extends JavaPlugin implements Listener{
	//The plugin instance
	private static Codetest plugin;
	//The api instance:
        private CCAPI api = null;
	
	@Override
	public void onEnable(){
		plugin = this;
		Bukkit.getPluginManager().registerEvents(this, this);
		//Check if the "ClearChat" plugin is enabled:
                if(Bukkit.getPluginManager().getPlugin("ClearChat").isEnabled()){
			api = ClearChat.getApi(plugin);
		}else{
			Bukkit.getPluginManager().disablePlugin(plugin);
		}
	}

	@Override
	public void onDisable(){
		plugin = null;
	}
	
	@EventHandler
	public void onChat(AsyncPlayerChatEvent e){
		// This is just a example. If you are making a swear plugin it's better just to cancel the event.
		if(e.getMessage().contains("BAD WORD")) {
		    //Clear the global chat with 100 lines where the message is: "A Player said a bad word!"	
                    api.clearChatGlobal(100, "A Player said a bad word!");
		}
	}
	
        //Get the instance
	public static Codetest getInstance(){
		return plugin;
	}
	
	
	
}
```

#More infomation coming soon!
