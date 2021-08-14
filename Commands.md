# About

#### Command building
Equipped with an all in one command builder you can build commands on the fly!
```JAVA
		CommandBuilder.use(Plugin plugin)
				.label("test")
				.example("/test")
				.explain("A test command")
				.limit("myplugin.test")
				.player((player, commandLabel, args) -> {
						
					return false;
				})
				.console((sender, commandLabel, args) -> {
					
					return false;
				})
				.tab((player, args, builder) -> builder.level(1).completeAt(2).filter(() -> Arrays.asList("1", "2")).collect())
				.register();
```


#### Command utility
Easily manage commands from the command map!
```JAVA
		Command cmd = CommandUtils.getCommandByLabel("test");
		if (cmd != null) {
			CommandUtils.unregister(cmd);
		}
```