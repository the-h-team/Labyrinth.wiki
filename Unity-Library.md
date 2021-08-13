# About
Each menu can be configured with different properties making the menu work how you need it to.
Read the javadoc for further explanation on what certain properties do.



### Pagination
The below example paginates the head database of labyrinth.
Building a paginated menu can be accomplished in ***3*** easy steps after customization you just need to specify:

**1.** A list element containing objects you wish to paginate 

**2.** Navigation to let the menu know how to respond 

**3.** A consumer in the event of a successful page turn 

```JAVA
		Menu m = MenuType.PAGINATED.build()
				.setTitle("&6&lHeads {0}/{1}")
				.setSize(Menu.Rows.ONE)
				.setHost(pl).setKey("test")
				.setProperty(Menu.Property.CACHEABLE, Menu.Property.RECURSIVE)
				.setStock(i -> i.addItem(new ListElement<>(CustomHead.Manager.getHeads()).setLimit(2).setPopulate((value, element) -> {
					element.setElement(value.get());
					element.setElement(edit -> edit.setTitle(value.name()).build());
					element.setClick(c -> {
						c.setCancelled(true);
						c.setHotbarAllowed(false);
					});
				})).addItem(b -> b.setElement(it -> it.setItem(SkullType.ARROW_BLUE_RIGHT.get()).setTitle("&5Next").build()).setNavigation(ItemElement.Navigation.Next).setSlot(4).setClick(c -> {
					c.setCancelled(true);
					c.setHotbarAllowed(false);
					c.setConsumer((p, success) -> {
						if (success) {
							i.open(p);
						}
					});

				})).addItem(b -> b.setElement(it -> it.setItem(SkullType.ARROW_BLUE_LEFT.get()).setTitle("&5Previous").build()).setNavigation(ItemElement.Navigation.Previous).setSlot(3).setClick(c -> {
					c.setCancelled(true);
					c.setHotbarAllowed(false);
					c.setConsumer((p, success) -> {
						if (success) {
							i.open(p);
						}
					});

				})))
				.orGet(me -> me instanceof PaginatedMenu && me.getKey().isPresent() && me.getKey().get().equals("test"));

		m.open(e.getPlayer());
```

### Singular

```JAVA
		Menu m = MenuType.SINGULAR.build()
				.setTitle("&6&lHeads {0}/{1}")
				.setSize(Menu.Rows.ONE)
				.setHost(pl).setKey("test")
				.setProperty(Menu.Property.CACHEABLE, Menu.Property.RECURSIVE)
				.setStock(i -> i.addItem(b -> b.setElement(it -> it.setItem(SkullType.ARROW_BLUE_RIGHT.get()).setTitle("&3Test").build()).setSlot(0).setClick(c -> {
					c.setCancelled(true);
					c.setHotbarAllowed(false);
					c.getElement().sendMessage("You clicked on test!");
				})))
				.orGet(me -> me instanceof SingularMenu && me.getKey().isPresent() && me.getKey().get().equals("test"));

		m.open(e.getPlayer());
```

### Printable

```JAVA
		Menu m = MenuType.PRINTABLE.build()
				.setTitle("&6&lPrinter")
				.setSize(Menu.Rows.ONE)
				.setHost(pl).setKey("test")
				.setStock(i -> i.addItem(b -> b.setElement(it -> it.setItem(SkullType.ARROW_BLUE_RIGHT.get()).build()).setSlot(0).setClick(c -> {
					c.setCancelled(true);
					c.setHotbarAllowed(false);
				})))
				.orGet(me -> me instanceof PrintableMenu && me.getKey().isPresent() && me.getKey().get().equals("test"))
				.addAction(click -> {
					click.setCancelled(true);
					click.setHotbarAllowed(false);
					if (click.getSlot() == 2) {
						String[] arguments = click.getParent().getName().split(" ");
						click.getElement().sendMessage(String.join(" ", arguments));
					}

				});

		m.open(e.getPlayer());
```