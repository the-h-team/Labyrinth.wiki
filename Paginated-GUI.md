## Hiding within the very same Singular GUI class is the pagination maker.
---

```JAVA
        Menu.Paginated<OfflinePlayer> menu = new PaginatedBuilder<>(Arrays.asList(Bukkit.getOfflinePlayers()))
                .forPlugin(Labyrinth.getInstance())
                .limit(28)
                .setAlreadyFirst("Hi no!")
                .setAlreadyLast("Low no")
                .setTitle("Hello")
                .setSize(InventoryRows.THREE)
                .setNavigationLeft(Items.getItem(Material.HEART_OF_THE_SEA, "&4Left"), 21, PaginatedClickAction::sync)
                .setNavigationBack(Items.getItem(Material.BARRIER, "&4Close"), 22, click -> {
                    click.getPlayer().closeInventory();
                })
                .setNavigationRight(Items.getItem(Material.HEART_OF_THE_SEA, "&3Right"), 23, PaginatedClickAction::sync)
                .setupBorder()
                .setBorderType(Material.IRON_BARS)
                .build()
                .setupProcess(process -> process.setItem(() -> new Item.Edit(SkullItem.Head.search(process.getContext())).setTitle(process.getContext().getName()).build()).setClick(click -> {
                    click.getPlayer().closeInventory();
                    click.getPlayer().sendMessage(process.getContext().getName() + " is who you clicked on.");
                })).build();

        menu.open(event.getPlayer());
```