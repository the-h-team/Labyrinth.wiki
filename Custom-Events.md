# About
Labyrinth provides you with an honest and true custom event system with subscription modularity and event handling. No parent interface required for listeners!

### Listening to events.
You have options on how you wish to listen to labyrinth events. You can create the formal listener with events you wish to edit...
```JAVA
Vent.register(Plugin plugin, Object listener);
```
```JAVA
public class TestListener {

	private final String[] list = new String[]{"Hempfest", "Boops", "Beeps"};

	@Subscribe(priority = Vent.Priority.HIGH)
	private void onJoin(DefaultEvent.Join e) {
		Player p = e.getPlayer();
		if (Arrays.stream(list).noneMatch(s -> p.getName().equals(s))) {
			e.setCancelled(true);
			e.setKickMessage("You are not whitelisted.");
		}
	}

	@Subscribe
	private void onCommunicate(DefaultEvent.Communication e) {
		DefaultEvent.Communication.Type type = e.getCommunicationType();
		Player p = e.getPlayer();
		switch (type) {
			case COMMAND:
				e.getCommand().ifPresent(c -> {
					String label = c.getText();
					if (label.equals("test")) {
						p.sendMessage("It works!");
						e.setCancelled(true);
					}
				});
				break;
			case CHAT:
				e.getMessage().ifPresent(m -> {
					BaseComponent[] b = new BaseComponent[]{TextLib.getInstance().textHoverable("", "&6&l" + p.getName(), "&7:&r " + m.getMessage().toLegacyText(), "&fHello!")};
					m.set(b);
				});
				break;

		}
	}


}
```
Or you can take the on the fly route with Subscriptions:
```JAVA
Vent.Subscription.Builder.target(DefaultEvent.Join.class).assign(Vent.Priority.HIGH).from(Plugin plugin).use((event, subscription) -> {}).finish();

Subscription<DefaultEvent.Join> sub = new Vent.Subscription(DefaultEvent.Join.class, Plugin plugin, Vent.Priority.HIGH, (event, subscription) -> {});

Vent.subscribe(sub);

```

### Creating events.
Creating events is simple and only requires an extension of the Vent object itself in order to be called.
```JAVA
public class PlayerTestEvent extends Vent {

	private final Player p;

	public PlayerTestEvent(Player p) {
		super(false);
		this.p = p;
	}

	public Player getPlayer() {
		return p;
	}

	
}
```

### Calling events.
```JAVA
		PlayerTestEvent event = new Vent.Call<>(new PlayerTestEvent(player)).run();

		if (!event.isCancelled()) {
			// do stuff.
		}

```