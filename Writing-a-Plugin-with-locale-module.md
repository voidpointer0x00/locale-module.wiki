# Preface
The source code can be found [here][SourceCodeUrl].

In this guide I'll write a plugin that sends a random quote from [quotable.io][QuotableIoUrl] using locale-module for sending messages. Besides the local-module, I'm also going to use [Lombok][LombokUrl].

# Getting Started

### Setting up Locale

After [setting up][DependencySetupUrl] the dependency, I would start from adding a `Locale` instance to the plugin.

```java
public final class RandomQuotePlugin extends JavaPlugin {
    private LocaleFileConfiguration locale;

    @Override public void onLoad() {
        locale = new LocaleFileConfiguration(this);
        locale.addDefaults(Message.values());
        locale.save();
    }
}
```

Then I will create a class with all the messages I need. <em>(Though, I won't add all the messages yet as I can't predict the full list :smile:)</em>

```java
// Lombok constructor generator. You can write a constructor yourself, but I prefer lombok.
@RequiredArgsConstructor
public enum Message implements voidpointer.spigot.framework.localemodule.Message {
    PLUGIN_ENABLED("&ePlugin &b{plugin}&e successfully enabled!"),
    PLUGIN_DISABLED("&ePlugin &b{plugin}&e has been disabled."),
    COULD_NOT_FETCH_QUOTE("&eI'm sorry, we couldn't find a quote for you :'("),   
    ;

    // This is also a Lombok annotation. Obviously you can write the getter yourself.
    @Getter private final String defaultMessage;

    @Override public String getPath() {
        return toString().toLowerCase().replace('_', '-');
    }
}
```

### First locale use

Let's just notify server that the plugin has been successfully enabled and disabled.

```java
@Override public void onEnable() {
    locale.localize(Message.PLUGIN_ENABLED).set("plugin", getName())
            .send(Bukkit.getConsoleSender());
}

@Override public void onDisable() {
    locale.localize(Message.PLUGIN_DISABLED).set("plugin", getName())
            .send(Bukkit.getConsoleSender());
}
```

### Command implementation

For the command I will use these two interfaces, so I can actually fetch a random quote and use it. Don't mind the implementation, it is off the topic :)

```java
public interface QuoteFetcher {
    CompletableFuture<Quote> fetchRandom();
}

public interface Quote {
    String getAuthor();

    String getContent();
}
```

Note that I'm using [CompletableFuture][CompletableFutureUrl] here. It helps reducing the server lag if you're using some sort of blocking API. In MC world it's generally a good practice to make blocking API calls in separate threads (i.e. databases or Mojang API), so that you don't load the main thread.

Create the command executor and add a Locale and QuoteFetcher in there with a method that will register the command for us.

```java
@RequiredArgsConstructor
public final class RandomQuoteCommandExecutor implements CommandExecutor {
    @NonNull private final Locale locale;
    @NonNull private final QuoteFetcher quoteFetcher;

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        // TODO ...
        return true;
    }

    public void register(final JavaPlugin plugin) {
        plugin.getCommand("random-quote").setExecutor(this);
    }
}
```

Now that we've created the command executor, it's time to actually register it :)

```java
@Override public void onEnable() {
    // OnlineQuoteFetcher is an implementation that I wrote for the QuoteFetcher interface
    new RandomQuoteCommandExecutor(locale, new OnlineQuoteFetcher(getLogger()))
            .register(this);
    // ...
}
```

And when it comes to the implementation I realise that there will be two cases:
1. A player issued the command;
2. It was something else that have issued the command (console, RCON or whatever).
In the first case I'm going to send the quote and allow the user to copy it on click. In the second case, well, let's just send the quote. So I need to add two more messages. Note that I'm using custom format for hover and click events from [2.0 update][2.0UpdateUrl], so that it will show «Copy the quote» message on hover and copy it on click.
```java
// ...
QUOTE_TO_PLAYER("\\(&e&o{content} &6© {author}) [hover{&eCopy the quote}] [click.copy{{content}}]" +
        " &7(Click to copy!)"),
QUOTE_TO_CONSOLE("&e&o{content} &6© {author}"),
// ...
```

And implement additional method in the `RandomQuoteCommandExecutor` that will choose the right `Message` instance for us depending on whether it was a player or not executing the command.

```java
private Message getAppropriateMessage(final CommandSender sender) {
    if (sender instanceof Player)
        return Message.QUOTE_TO_PLAYER;
    return Message.QUOTE_TO_CONSOLE;
}
```

So now the only thing that's left is the logic implementation.

```java
@Override
public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
    quoteFetcher.fetchRandom().thenAcceptAsync(randomQuote -> {
        if (randomQuote == null) {
            locale.localize(Message.COULD_NOT_FETCH_QUOTE).send(sender);
            return;
        }
        locale.localize(getAppropriateMessage(sender))
                .set("content", randomQuote.getContent())
                .set("author", randomQuote.getAuthor())
                .send(sender);
    });
}
```

The use of [CompletableFuture][CompletableFutureUrl] may look a bit confusing at the first glance if you've never seen it before, but in fact the code is very simple.

[SourceCodeUrl]: https://github.com/NyanGuyMF/RandomQuotePlugin
[QuotableIoUrl]: https://github.com/lukePeavey/quotable
[LombokUrl]: https://projectlombok.org/setup/maven

[DependencySetupUrl]: https://github.com/NyanGuyMF/locale-module/wiki
[2.0UpdateUrl]: https://github.com/NyanGuyMF/locale-module/releases/tag/2.0
[CompletableFutureUrl]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html