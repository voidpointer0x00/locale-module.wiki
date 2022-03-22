## Adding Locale Module to your project

### Maven setup
```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>com.github.NyanGuyMF</groupId>
    <artifactId>locale-module</artifactId>
    <version>2.0</version>
  </dependency>
</dependencies>
```
### Grade setup
```gradle
allprojects {
  repositories {
    maven { url 'https://jitpack.io' }
  }
}

dependencies {
  implementation 'com.github.NyanGuyMF:locale-module:2.0'
}
```
### Runtime configuration
Besides just getting access to API for development, you'll also need to include the module
to your runtime — resulting `.jar` archive file. With Maven you can use `maven-shade-plugin`.

Maven Shade Plugin configuration
At first add the plugin.
```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>3.2.4</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>shade</goal>
      </goals>
      <configuration>
        <relocations>
          <!-- relocation -->
        </relocations>
        <createDependencyReducedPom>false</createDependencyReducedPom>
      </configuration>
    </execution>
  </executions>
</plugin>
```
And then set up a relocation. The relocation thing will copy-paste the library code "from" `pattern` "into" `shadedPatter`.
```xml
<relocation>
  <pattern>voidpointer.spigot.framework</pattern>
  <shadedPattern>${your.plugin.package}.api</shadedPattern>
</relocation>
```
Where `${your.plguin.package}` is the path to your `JavaPlguin` class. For example, the package for Bukkit version of
[LuckPerms][LuckPermsUrl] plugin would be `me.lucko.luckperms.bukkit`.

[LuckPermsUrl]: https://github.com/LuckPerms/LuckPerms