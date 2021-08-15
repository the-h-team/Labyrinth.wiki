# About
Create your own custom craftable items with ease!

#### Building
Below is an example building a sword that takes normal diamond and stick plus a special item to craft.

```JAVA
		Item item = new Item(Material.DIAMOND_SWORD, "&bSword of balthazar")
				.setItem('D', Material.DIAMOND)
				.setItem('S', Material.STICK)
				.setItem('I', new Item.Edit(Material.POTION).setTitle("Ingredient").build())
				.setKey("sword_of_balthazar")
				.buildStack()
				.shapeRecipe("I", "D", "I",
				             "I", "D", "I",
				             "I", "S", "I");
		item.register();
```