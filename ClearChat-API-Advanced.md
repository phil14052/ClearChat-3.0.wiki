#ClearChat API - Advanced

##Installing the api:
To see how to install the api please go to: https://github.com/phil14052/ClearChat-3.0/wiki/ClearChat-API---Basics

##API methods:

Method| Description
--- | ---
`clearChatGlobal()` | Clears the global chat.
`clearChatGlobal(boolean inGamePlayersOnly)` | Clears the global chat.
`clearChatGlobal(int lines)` | Clears the global chat.
`clearChatGlobal(boolean inGamePlayersOnly, int lines)` | Clears the global chat.
`clearChatGlobal(boolean inGamePlayersOnly, String message)` | Clears the global chat.
`clearChatGlobal(String message)` | Clears the global chat.
`clearChatGlobal(int lines, String message)` | Clears the global chat.
`clearChatGlobal(boolean inGamePlayersOnly, int lines, String message)` | Clears the global chat.
`clearChatPersonal(Player p)` | Clears the personal chat of p
`clearChatPersonal(Player p, String message)` | Clears the personal chat of p
`clearChatPersonal(Player p, int Lines)` | Clears the personal chat of p
`clearChatPersonal(Player p, int Lines, String message)` | Clears the personal chat of p
`toggleGlobalMute()` | Toggles the global chat
`muteGlobalMute()` | Mutes the global chat
`unMuteGlobalMute()` | Unmutes the global chat
`isGlobalChatMuted()` | Returns true if global chat is muted
`togglePlayerChat(Player p)` | Toggles the player chat
`disablePlayerChat(Player p)` | Disables the players chat
`enablePlayerChat(Player p)` | Enables the players chat
`isPlayerChatDisabled(Player p)` | Returns true if the players chat is disabled
`getAutoClearInterval()` | Returns the interval of the autoclear
`setAutoClearInterval(int interval)` | Sets the interval of the autoclear
`toggleAutoClear()` | Toggles auto clear
`isAutoClearEnabled()` | Returns true if auto clear is enabled
`setAutoClearEnabled(boolean value)` | Set if autoclear is enabled

##Custom events:

###ChatToggleEvent  
_Called when chat gets muted_  

__Cancellable:__ _True_  

Method| Description
--- | ---
`getChatToggleType()` | Returns the enum: "ChatToggleType".
`getPlayers()` | Returns the affected players - Can return null.
`getFirstPlayer()` | Returns the first affected players - Used when ChatToggleType equals PERSONAL

###GlobalChatClearEvent
_Called when the global chat is cleared_  

__Cancellable:__ _True_  

Method| Description
--- | ---
`getPlayers()` | Returns the affected players - Can return null.
`getLines()` | Returns the amount of lines cleared
`setLines(int lines)` | Sets the amount of lines cleared
`isWithMessage()` | Returns true if clear is with message

###PersonalChatClearEvent
_Called when the global chat is cleared_  

__Cancellable:__ _True_  

Method| Description
--- | ---
`getPlayer()` | Returns the affected player
`getLines()` | Returns the amount of lines cleared
`setLines(int lines)` | Sets the amount of lines cleared
`isWithMessage()` | Returns true if clear is with message

