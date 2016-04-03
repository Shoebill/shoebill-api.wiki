If you want to respond to events such as OnPlayerConnect, OnPlayerDisconnect and OnPlayerSpawn, you will have to register an EventHandler to the EventManager. In your Gamemode’s main class you inherit a method called getEventManager() from the abstract Gamemode class of the Shoebill API. You can take a look at [EventManager’s API documentation](http://shoebill.github.io/apidoc/util-event/reference/net/gtaun/util/event/package-summary.html).

# Code

```java
@Override
protected void onEnable() throws Throwable {
    EventManager eventManager = getEventManager();
    eventManager.registerHandler(PlayerConnectEvent.class, e -> {
        //Handle OnPlayerConnect here
    });
}
```

As you can see, you register an EventHandler via the .registerHandler() method. The first parameter is the class of an specific event that you want to handle. You can also make your own events, but that’s not part of this tutorial. Here you can see a list of all player-related events: [API Documentation](http://shoebill.github.io/apidoc/reference/net/gtaun/shoebill/event/player/package-summary.html).

The second parameter is the event handler which can be displayed as a lambda function. You can also do it the old fashion way, but it is much harder to read:

```java
eventManager.registerHandler(PlayerConnectEvent.class, new EventHandler<PlayerConnectEvent>() {
    @Override
    public void handleEvent(PlayerConnectEvent event) throws Throwable {
        //Handle OnPlayerConnectHere                
    }
});
```

You can access the Event’s object via the ```event``` or ```e``` parameter, depending on how you named it. Every event can have it’s own functions. Common functions of events are interrupt() and disallow().

# interrupt()

The interrupt function will prevent the EventManager from continuing the further execution of the event in it’s event chain. This method affects only Shoebill and will not stop the server from continuing to execute it.

# disallow()

The disallow function will prevent the EventManager and server from continuing the further execution of the event. It can also have different effects, depending on the Event’s type.

# EventManagerNodes

You can create EventManagerNodes that can be destroyed and delete after you used them, by using the eventManager.createChildNode() function. This childnode will still receive events that are dispatched via any EventManager, but can be destroyed after it has been used.

# Full Example

```java
EventManager eventManager = getEventManager();
eventManager.registerHandler(PlayerConnectEvent.class, event -> { //Register OnPlayerConnect handler.
    Player player = event.getPlayer(); //Get the connected player instance.
    player.sendMessage(Color.GREEN, "Hello " + player.getName() + " and welcome on my server!"); //Send personal message to player.
    Server.get().sendMessageToAll(Color.LIGHTBLUE, "* " + player.getName() + " joined the server."); //Send message to all players on server.
});

eventManager.registerHandler(PlayerDisconnectEvent.class, event -> { //Register OnPlayerDisconnect handler.
    Player player = event.getPlayer(); //Get the disconnected player instance.
    Server.get().sendMessageToAll(Color.LIGHTRED, "* " + player.getName() + " left the server."); //Send leave-message to all players on server.
});
```