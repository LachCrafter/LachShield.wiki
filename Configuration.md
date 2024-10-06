Here you will find how to configure the LachShield plugin.

To get started on editing the LachShield config, start by locating the `config.yml` file in the `LachShield` folder in the `plugins` folder.

The configuration may look something like this:

```yaml
# LachShield config
# We use minimessages and the colourformat.
# Learn more here: https://docs.advntr.dev/minimessage/format.html

# Ip limit
ip_limit:
  enabled: true
  max_accounts_per_ip: 3
  kick_message: "<red>>You have reached the account limit on the server!"

# PreventNetherRoof
prevent_nether_roof:
  enabled: false
  warning_message: "<red>You cannot enter the Nether roof!"

# Broadcast messages
broadcast:
  prefix: "<dark_aqua>[<red>Broadcast<dark_aqua>]" # remove the text for no prefix
  messagecolour: "<gold>"

# Kick AFK players after some minutes
afk:
  enabled: false
  afk_timeout_minutes: 15
  kick_message: "<red>You have been disconnected for AFK."

# Avoids other players to see some player data through hacks.
obfuscate-player-data:
  enabled: false
  to-obfuscate:
    health: true
    ping: true
    stackSize: true
    durability: true
    difficulty: true
    onGround: true
```

As stated in the header of the config, we use the MiniMessage format, you can learn more about that at the official [minimessage documentation](https://docs.advntr.dev/minimessage/format.html).
But we will still go through some basics.

Let's get started by actually editing the config. We will start by editing the `max_account _per_ip` limit value.
You can turn the account per ip limit off by setting the limit to -1. You can put every number there expect too large numbers and negative numbers (except `-1` for disabling the limit.) The too large numbers are `<9223372036854775807`.

Now, we will edit the `kick_message` value.
As I said multiple times here, we are using the minimessage format (read more above). So you want to use  
`"<black>You have too many accounts on the server"` to make the message black for example.