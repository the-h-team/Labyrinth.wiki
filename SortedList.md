```JAVA
		Map<OfflinePlayer, Long> playerLongMap = new HashMap<>();
		for (OfflinePlayer op : Bukkit.getOfflinePlayers()) {
			playerLongMap.put(op, op.getLastPlayed());
		}
		SortedList<OfflinePlayer> list = new SortedList<>();
		list.forLong(playerLongMap);
		list.compare((o1, o2) -> Long.compare(o2.getLastPlayed(), o1.getLastPlayed()));
		list.limit(10);
		list.start((page, max) -> {
			e.getPlayer().sendMessage("--------------------");
		});
		list.finish((page, max) -> {
			e.getPlayer().sendMessage("--------------------");
			TextLib lib = TextLib.getInstance();
			int next = page + 1;
			int last = Math.max(page - 1, 1);
			TextComponent tc = null;
			if (next <= max) {
				tc = lib.wrap(lib.textHoverable("", "Next > ", "")).accept(() -> {
					list.get(next);
					e.getPlayer().sendMessage("Now on page " + next);
				}).toReal();
			}
			if (tc == null) {
				tc = lib.textHoverable("", "Next >", "");
			}
			tc.addExtra(lib.wrap(lib.textHoverable("", "Previous <", "")).accept(() -> {
				list.get(last);
				e.getPlayer().sendMessage("Now on page " + last);
			}).toReal());
			e.getPlayer().spigot().sendMessage(tc);
		});
		list.decorate((object, page, max, placement, d, l) -> {
			e.getPlayer().sendMessage(object.getName() + " last played " + new Date(l).toInstant().atZone(ZoneId.systemDefault()).toLocalDate().toString());
		});
		list.get(1);
```