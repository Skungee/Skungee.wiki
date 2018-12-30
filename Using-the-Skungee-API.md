# Skungee API

This wiki tutorial will go over how to use the Skungee API.
Skungee allows plugin developers to access the entire Bungeecord API from Spigot and send data packets between these said servers all in the network.

To begin with Skungee you will need to grab the dependency of Skungee. Skungee currently uses Jitpack and can be done in the following format for Maven or Gradle;

Jitpack: https://jitpack.io/#TheLimeGlass/Skungee/1.0.9a

### Maven
In your `pom.xml` add:
```xml
<repositories>
  <repository>
      <id>jitpack.io</id>
      <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
    <groupId>com.github.TheLimeGlass</groupId>
    <artifactId>Skungee</artifactId>
    <version>1.0.9a</version>
</dependency>

```
### Gradle
In your `build.gradle` add: 
```groovy
repositories {
  jcenter()
  maven {
    url 'https://jitpack.io'
  }
}

dependencies {
  compile 'com.github.TheLimeGlass:Skungee:1.0.9a'
}
```
Check the link above for SBT and leiningen support.

All main API methods are shared in SkungeeAPI class https://github.com/TheLimeGlass/Skungee/blob/master/src/main/java/me/limeglass/skungee/api/SkungeeAPI.java

## Spigot side
An example of getting the servers players are on;
```java
SkungeePlayer[] skungees = SkungeeAPI.getPlayersFrom((Player[]) players); //un-needed cast, just example for explanation.
SkungeePacket packet = new SkungeeAPI.SkungeePacketBuilder()
		.withType(SkungeePacketType.PLAYERSERVER)
		.withPlayers(skungees)
		.isReturnable(true)
		.build();
Set<String> servers = new HashSet<>();
try {
	servers = (Set<String>) SkungeeAPI.sendPacket(packet);
} catch (IllegalAccessException e) {
	e.printStackTrace();
}
```
The above will send a request to the Bungeecord and return a set of the servers in matching order of the player array input.

Alternatively you can also just directly send the packet and listen in via the event handler.
Good for when you want to handle a packet type as a group of them.
You can also directly input the server platforms main player handler object.
```java
new SkungeeAPI.SkungeePacketBuilder()
		.withType(SkungeePacketType.PLAYERSERVER)
		.withPlayers((Player[]) players)
		.isReturnable(true)
		.send();

@EventHandler
public void onPacketReturning(SkungeeReturnedEvent event) {
	if (event.getPacket().getType() == SkungeePacketType.PLAYERSERVER)
		Set<String> servers = (Set<String>) event.getReturnedObject();
}
```
Spigot side Skungee events include;
```
SkungeeReturnedEvent - Called when the returned value from Bungeecord comes back from the SkungeePacket. Not cancellable.
SkungeeSendingEvent - Called when sending a SkungeePacket to the Bungeecord.
SkungeeReceivedEvent - Called when a BungeePacket has been received from Bungeecord.
SkungeeReturningEvent - Called when a BungeePacket is requesting a returned value.
```


