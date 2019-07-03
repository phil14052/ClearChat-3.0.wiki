# Commands & Permissions

Commands | Permissions
--- | --- 
`/clearchat` | `None`
`/clearchat reload` | `clearchat.reload`
`/clearchat mutechat` | `clearchat.commands.mutechat`
`/clearchat mutechat (global)` | `clearchat.commands.mutechat.global`
`/clearchat mutechat (personal) [player]` | `clearchat.commands.mutechat.personal`
`/clearchat global` | `clearchat.commands.global`
`/clearchat global -s` | `clearchat.commands.global.silent` 
`/clearChat global -a` | `clearchat.commands.global.anonymous`
`/clearchat personal [-m]` | `clearchat.commands.personal`
`/clearchat gui` | `none`

---
>* __()__ - _Required arguments_
* __[]__ - _Optional arguments_
* __-s__ - _Silent (No message)_
* __-a__ - _Anonymous (Will not display the name)_
* __-m__ - _No message_

---

#Other permissions:

Permission | Description
--- | ---
`clearchat.mutechat.bypass` | If a player has muted their or the global chat the players with this permission can still chat.
`clearchat.custom` | In the config you can add some of your own permissions nodes
`clearchat.global.bypass` | If you have this permission. Then your chat will not be cleared on global clear.

