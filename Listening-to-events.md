The Sponge API has a number of "events" which we can subscribe to. This means that some of our code will run every time a certain event happens.

A full list of all available events can be found [here](https://jd.spongepowered.org/7.2.0/org/spongepowered/api/event/Event.html), under the **All Known Subinterfaces** section.

For this example, I'm going to create a listener for the [`ClientConnectionEvent.Join`](https://jd.spongepowered.org/7.0.0/org/spongepowered/api/event/network/ClientConnectionEvent.Join.html) event. As the JavaDocs explain, this event is "called" (it happens) when *a Player joins the World for the first time after their initial connection*. We can use this event to run code when a player logs in.

Listeners are created using the `registerListener` function.

#### init.js
```javascript
registerListener(ClientConnectionEvent.Join.class, function(event) {
    // Do something with the event
})
```

The JavaDocs detail all of the methods (functions) the event object will have, under **Method Summary**.

![](https://i.imgur.com/tpl1oEh.png)

This this case, the `getTargetEntity` method lets us obtain the Player that joined.

We can then use other parts of the Sponge API to construct a text message, and send it to the player. The exact details on how to do this are outside the scope of this tutorial. The [SpongeDocs](https://docs.spongepowered.org/stable/en/plugin/index.html) contain lots of guidance on how to use different parts of the API. 

#### init.js
```javascript
registerListener(ClientConnectionEvent.Join.class, function(e) {
    var player = e.getTargetEntity();
    var message = Text.builder("Hello and welcome to my server!").color(TextColors.GREEN).build();
    player.sendMessage(message);
})
```

tapir will automatically bind this listener to the script, so it will be unregistered (and then re-registered if it's still present) when the script reloads.