This page helps you configuring LachShield.

The LachShield configuration might look something like this:
```yaml
# LachShield config
# We use MiniMessages and the color format.
# Learn more about the syntax here: https://docs.advntr.dev/minimessage/format.html

# General plugin messages.
messages:
  noPermission: "<red>You don't have permission to execute this command!"
  reloadSuccess: "<green>The LachShield configuration has been successfully reloaded."

# Limit connections that come from the same IP address.
IPLimiter:
  enabled: true
  maxAccountsPerIp: 3
  kickMessage: "<red>You have reached the account limit on the server!"
...
```

## Enabling/Disabling features
```yaml
SomeFeature:
  enabled: true
```
You can enable/disable each feature. Disabled features will still be available to be turned on in-game by an admin.

## Feature settings
```yaml
SomeFeature:
  enabled: true
  SomeSetting: 3
  SomeMessage: "<white>Lorem ipsum dolor sit amet."
```
You can edit settings or messages of some features directly in the config.

When you are done with editing the config, you can reload the feature in-game or in the console with `/lachshield reload <featureName>`.