# About

### Listening to events.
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

### Creating events.
```JAVA
```