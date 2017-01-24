#ClearChat API - Advanced

##Installing the api:
To see how to install the api please go to: https://github.com/phil14052/ClearChat-3.0/wiki/ClearChat-API---Basics

##API methods:

```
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
```

##Custom events: