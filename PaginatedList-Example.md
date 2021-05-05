```JAVA
			List<OfflinePlayer> list = new LinkedList<>();
			Collections.addAll(list, Bukkit.getOfflinePlayers());
			PaginatedList<OfflinePlayer> t = new PaginatedList<>(list)
					.limit(10)
					.compare((o1, o2) -> Long.compare(o2.getLastPlayed(), o1.getLastPlayed()))
					.start((page, max) -> {
						p.sendMessage("--------------------");
					});

			t.finish((page, max) -> {
				p.sendMessage("--------------------");
				TextLib lib = TextLib.getInstance();
				int next = page + 1;
				int last = Math.max(page - 1, 1);
				List<BaseComponent> toSend = new LinkedList<>();
				if (page == 1) {
					if (page == max) {
						toSend.add(lib.textHoverable("", "&8« ", "You are on the first page already."));
						toSend.add(lib.textHoverable("&f<&7" + page + "&f/&7" + max + "&f>", "", ""));
						toSend.add(lib.textHoverable("", " &8»", "You are already on the last page."));
						p.spigot().sendMessage(toSend.toArray(new BaseComponent[0]));
						return;
					}
					toSend.add(lib.textHoverable("", "&8« ", "You are on the first page already."));
					toSend.add(lib.textHoverable("&f<&7" + page + "&f/&7" + max + "&f>", "", ""));
					toSend.add(lib.wrap(lib.textHoverable("", " &3»", "")).accept(() -> {
						t.get(next);
						p.sendMessage("Now on page " + next);
					}).toReal());
					p.spigot().sendMessage(toSend.toArray(new BaseComponent[0]));
					return;
				}
				if (page == max) {
					toSend.add(lib.wrap(lib.textHoverable("", "&3« ", "")).accept(() -> {
						t.get(last);
						p.sendMessage("Now on page " + last);
					}).toReal());
					toSend.add(lib.textHoverable("&f<&7" + page + "&f/&7" + max + "&f>", "", ""));
					toSend.add(lib.textHoverable("", " &8»", "You are already on the last page."));
					p.spigot().sendMessage(toSend.toArray(new BaseComponent[0]));
					return;
				}
				if (next <= max) {
					toSend.add(lib.wrap(lib.textHoverable("", "&3« ", "")).accept(() -> {
						t.get(last);
						p.sendMessage("Now on page " + last);
					}).toReal());
					toSend.add(lib.textHoverable("&f<&7" + page + "&f/&7" + max + "&f>", "", ""));
					toSend.add(lib.wrap(lib.textHoverable("", " &3»", "")).accept(() -> {
						t.get(next);
						p.sendMessage("Now on page " + next);
					}).toReal());
					p.spigot().sendMessage(toSend.toArray(new BaseComponent[0]));
				}
			}).decorate((player, page, max, placement) -> {
				if (player == null) {
					send(p, "Value is null");
				} else {
					send(p, "&7#&f" + placement + " &6" + player.getName() + " &f&l: &e" + new Date(player.getLastPlayed()).toInstant().atZone(ZoneId.systemDefault()).toLocalDate().toString());
				}
			}).get(1);
```

The above example will provide you with this layout.

![](https://i.gyazo.com/b4a68a0c08d5a2e9e7baa066ec0cd1da.png)