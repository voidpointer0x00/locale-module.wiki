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
### 
After that you're going to need to include the module's code into your build. To do so you can use [maven-shade-plugin][ShadePluginUrl] *I've yet to work with Gradle, so you'll have to do some research on your own*. The xml below will add the plugin to your project and make it automatically relocate the module's code into your build inside `${your.project.package}.api` package.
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
          <!-- Locale Module relocation -->
          <relocation>
            <pattern>voidpointer.spigot.framework</pattern>
            <shadedPattern>${your.plugin.package}.api</shadedPattern>
          </relocation>
        </relocations>
        <createDependencyReducedPom>false</createDependencyReducedPom>
      </configuration>
    </execution>
  </executions>
</plugin>
```
After building the project you'll see two files `original-${project.name}.jar` and `${project.name}.jar`. The original includes **only your** code and the other one comes with all dependencies that you include.

If you get lost a bit with the Shade plugin, you can go and take a look at other plugins configuration, for example here's [ProtocolLib][ProtocolPomUrl] and my [VoidWhitelist][WhitelistPomUrl] *(my project uses the locale module, so you can check out the usage there)*.

## Next Page: [Getting Started | API »][APIWikiUrl]

[ShadePluginUrl]: https://maven.apache.org/plugins/maven-shade-plugin/
[ProtocolPomUrl]: https://github.com/dmulloy2/ProtocolLib/blob/d361526371262fe28155948d0ec7eae70a852470/pom.xml#L40
[WhitelistPomUrl]: https://github.com/NyanGuyMF/VoidWhitelist/blob/697bc2bc8b430ae1354826f02ebc5c8d6d99672b/pom.xml#L61
[APIWikiUrl]: https://github.com/NyanGuyMF/locale-module/wiki/Getting-Started-%7C-API