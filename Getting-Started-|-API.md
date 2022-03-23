# Introduction
The three objects that you're going to interact with will be [Message][MessageUrl], [LocalizedMessage][LocalizedMessageUrl] and [Locale][LocaleUrl].

The `Message` interface is basically a description of your config entries: it provides an access to the `path` inside your config that points to the `String` message and holds a `defaultMessage` or fallback message some may say that will be used in case your configuration is missing message

The `LocalizedMessage` is a `Message` that have been fetched from `Locale`. It gives you an ability to modify and send the message to one or a set of [CommandSender][CommandSenderUrl] objects. The [SpigotLocalizedMessage][SpigotLocalizedMessageUrl] implementation will automatically parse a specially formatted [Hover][HoverEventUrl] and [Click][ClickEventUrl] events inside the message and send it as a [TextComponent][TextComponentUrl] object. So you don't have to worry about dealing with JSON messages and TextComponents as long as you configure it in the right way :)

The `Locale` interface provides an API to fetch `LocalizedMessage` objects from your configuration. The configuration location differs by the implementation you use. Currently there're a few options: [ConfigurationSection][ConfigurationSectionUrl] that's inside any of your existing configurations *(i.e. [Plugin#getConfig()][PluginGetConfigUrl])*, a single `locale.yml` file or multiple translations across `locale-{language}.yml` files. All those implementations barely require any setup and are pretty much ready to use as soon as you create an instance.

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
[]: 
[]: 
[]: 

[LocaleConfigurationSectionUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/config/LocaleConfigurationSection.java#L22
[LocaleFileConfigurationUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/config/LocaleFileConfiguration.java#L32
[TranslatedLocaleFileConfigurationUrl]: https://github.com/NyanGuyMF/locale-module/blob/25cece27b18fc73b457e2da04ec779ace887d285/src/main/java/voidpointer/spigot/framework/localemodule/config/TranslatedLocaleFileConfiguration.java#L26