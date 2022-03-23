# Introduction
The three objects that you're going to interact with will be [Message][MessageUrl], [LocalizedMessage][LocalizedMessageUrl] and [Locale][LocaleUrl].

The `Message` interface is basically a description of your config entries: it provides an access to the `path` inside your config that points to the `String` message and holds a `defaultMessage` or fallback message some may say that will be used in case your configuration is missing message

The `LocalizedMessage` is a `Message` that have been fetched from `Locale`. It gives you an ability to modify and send the message to one or a set of [CommandSender][CommandSenderUrl] objects. The [SpigotLocalizedMessage][SpigotLocalizedMessageUrl] implementation will automatically parse a specially formatted [Hover][HoverEventUrl] and [Click][ClickEventUrl] events inside the message and send it as a [TextComponent][TextComponentUrl] object. So you don't have to worry about dealing with JSON messages and TextComponents as long as you configure it in the right way :)

The `Locale` interface provides an API to fetch `LocalizedMessage` objects from your configuration. The configuration location differs by the implementation you use. Currently there're a few options: [ConfigurationSection][ConfigurationSectionUrl] that's inside any of your existing configurations *(i.e. [Plugin#getConfig()][PluginGetConfigUrl])*, a single `locale.yml` file or multiple translations across `locale-{language}.yml` files. All those implementations barely require any setup and are pretty much ready to use as soon as you create an instance.

## Message interface
The common use of `Message` will be an enum with you messages. **Important note**: it is not neccessary to use `Message` objects, but it's a much easier way of managing you locale and you'll see why.
```java
public enum CommonMessage implements Message {
    PLUGIN_ENABLED("&ePlugin &6{plugin}&e just enabled."),
    PLUGIN_DISABLED("&ePlugin &6{plugin}&e has been disabled."),
    PLAYER_KICKED("&ePlayer &6{player}&e has been kicked from the server."),
    ;

    private final String defaultMessage;

    CommonMessage(final String defaultMessage) {
        this.defaultMessage = defaultMessage;
    }

    @Override public String getPath() {
        // changes "PLUGIN_ENABLED" to "plugin-enabled"
        // so that it is easier to read for an end-user 
        return toString().toLowerCase().replace('_', '-');
    }

    @Override public String getDefaultMessage() {
        return defaultMessage;
    }
}
```
So once you've written this code you can add as many other messages as you want. This one in particular represents the following yaml configuration:
```yaml
# the "messages:" part is very important: by default all implementations
#   will search for "messages:" section and fetch messages from there.
messages:
  plugin-enabled: '&ePlugin &6{plugin}&e just enabled.'
  plugin-disabled: '&ePlugin &6{plugin}&e has been disabled.'
  player-kicked: '&ePlayer &6{player}&e has been kicked from the server.'
```
So let's say you want to add a `kick-message` for your plugin. To do so all you have to do is just add another line to your `enum`.
```java
KICK_MESSAGE("&cYou have been kicked for &6{reason}&c."),
```

## LocalizedMessage interface
This is a quite powerful tool for managing your messages. You can get a LocalizedMessage object by using the [#localize()][LocalizeUrl] method. And let's assume that this is one of your commands, so you can notify a command sender about the result.
```java
Locale locale = ...;
locale.localize(CommonMessage.PLAYER_KICKED).set("player", playerName).send(sender);
```
Basically that all you'll need regarding `LocalizedMessage`. Very straightforward interface.

## Locale interface
### API overview

To be written

### Implementations

The module comes with a few [Locale][LocaleUrl] implementations: [LocaleConfigurationSection][LocaleConfigurationSectionUrl], [LocaleFileConfiguration][LocaleFileConfigurationUrl] and [TranslatedLocaleFileConfiguration][TranslatedLocaleFileConfigurationUrl]. So let's take a look at them and you'll decide which one of those you'll need in your project.


[MessageUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/Message.java#L18
[LocalizedMessageUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/LocalizedMessage.java#L23
[LocaleUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/Locale.java#L18
[CommandSenderUrl]: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/command/CommandSender.html
[SpigotLocalizedMessageUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/config/SpigotLocalizedMessage.java#L35
[HoverEventUrl]: https://ci.md-5.net/job/BungeeCord/ws/chat/target/apidocs/net/md_5/bungee/api/chat/HoverEvent.html
[ClickEventUrl]: https://ci.md-5.net/job/BungeeCord/ws/chat/target/apidocs/net/md_5/bungee/api/chat/ClickEvent.html
[TextComponentUrl]: https://ci.md-5.net/job/BungeeCord/ws/chat/target/apidocs/net/md_5/bungee/api/chat/TextComponent.html
[ConfigurationSectionUrl]: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/configuration/ConfigurationSection.html
[PluginGetConfigUrl]: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/plugin/Plugin.html#getConfig()
[LocalizeUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/Locale.java#L23
[]: 
[]: 

[LocaleConfigurationSectionUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/config/LocaleConfigurationSection.java#L22
[LocaleFileConfigurationUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/config/LocaleFileConfiguration.java#L32
[TranslatedLocaleFileConfigurationUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/config/TranslatedLocaleFileConfiguration.java#L26