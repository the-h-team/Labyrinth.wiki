# 1. String formatting
---

## **Coloring**

*NOTE: The HEX ColorType will translate MC color codes as-well as HEX.*
  - Static use, codename : "The Static Abuser";
```JAVA
StringUtils.use(String text).translate() // <-- Return's color translated string. Automatically implements HEX support.
```
  - Instantiation : 
```JAVA
new ColoredString(String text, ColorType type).toString(); // Valid color types : {ColoredString.ColorType.MC, ColoredString.ColorType.HEX}
```
## **Components**
  - Instantiation : 
```JAVA
new ColoredString(String text, ColorType.MC_COMPONENT).toComponent(); // Fills and colors a text component body.
```
```JAVA
new NewComponent().{textHoverable, textRunnable, textSuggestable} // Create an action written TextComponent automatically color translated. (Accepts HEX)
```
  - Pre-1.15 : 
```JAVA
new OldComponent().{textHoverable, textRunnable, textSuggestable} // Create an action written TextComponent automatically color translated. (Doesn't accept HEX)
```
  - Universal : 
```JAVA
TextLib.getInstance().{textHoverable, textRunnable, textSuggestable} // Create an action written TextComponent automatically color translated. (HEX support automatically applied)
```
---
# 2. Regex matching
---
## **Case Insensitive string regex**
```JAVA
StringUtils.use(String context).containsIgnoreCase(String target) // Check if a string contains the same character set regardless of case sensitivity.
```
---
# 3. List pagination
---
## **Non-sorted Colored List**
  - Normal : 
```JAVA
PaginatedAssortment menu = new PaginatedAssortment(Player p, Collection<String> yourList); // Create a new paginated instance then proceed editing
menu.setListTitle("Your List Title Ex. 'Help Menu'"); // Assign a title to the list
menu.setListBorder("▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬"); // Assign a border for the navigation seperation
menu.setNavigateCommand("yourcommandhere"); // Assign the command to be ran upon navigation, page number automatically assigned. Ex. '"help" *-->* /help #pageNum'
menu.setLinesPerPage(10); // Set the max amount of lines to be displayed per page (Ignoring border,title and navigation)
menu.export(1); // Send the configured list to the player @ a specific page.
```
  - Interactable : 
```JAVA
PaginatedAssortment menu = new PaginatedAssortment(Player p, Collection<String> yourList); // Create a new paginated instance then proceed editing
menu.setListTitle("Your List Title Ex. 'Player List'"); // Assign a title to the list
menu.setNormalText("&aI am ");
menu.setHoverText("&#787674%s");
menu.setHoverTextMessage("&7Click to run command for &6%s");
menu.setListBorder("▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬"); // Assign a border for the navigation seperation
players.setCommandToRun("yourcommandhere %s"); // Assign a command to perform when an entry is clicked. %s is the entry clicked.
menu.setNavigateCommand("yourcommandhere"); // Assign the command to be ran upon navigation, page number automatically assigned. Ex. '"help" *-->* /help #pageNum'
menu.setLinesPerPage(10); // Set the max amount of lines to be displayed per page (Ignoring border,title and navigation)
menu.exportFancy(1); // Send the configured list to the player @ a specific page.
```
## **Sorted Colored List**
  - Double & Long : 
```JAVA
PaginatedAssortment menu = new PaginatedAssortment(Player p, Map<String, Long> longMap?orNull, Map<String, Double> doubleMap?orNull); // Create a new paginated instance then proceed editing 
if (Bukkit.getVersion().contains("1.16")) { // Extra check to include in-line HEX codes
menu.setListTitle("&7&m------------&7&l[&6&oTop Blah&7&l]&7&m------------"); // Set the list title
menu.setNormalText(""); // Assign text to the component that is first and is NOT interactable.
menu.setHoverText(" &#787674# &#0eaccc&l" + "%s" + " &#00fffb&o" + "%s" + " &#787674: &#ff7700&l" + "%s"); // Assign the format to the hoverable text that IS interactable. The format goes in order. First %s is placement in # second %s is the placeholder and the third %s is the amount.
menu.setHoverTextMessage("&6" + "%s" + " &a&oplaces &7#&6" + "%s" + "&a&o on page " + "%s" + "."); // The first %s in the ordering here is the entry, second is the placement and third is the page number.
menu.setListBorder("&7&m▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬"); // Assign a border for the navigation seperation.
} else {
menu.setListTitle("&7&m------------&7&l[&6&oTop Blah&7&l]&7&m------------");
menu.setNormalText("");
menu.setHoverText(" &7# &3&l" + "%s" + " &b&o" + "%s" + " &7: &6&l" + "%s");
menu.setHoverTextMessage("&6" + "%s" + " &a&oplaces &7#&6" + "%s" + "&a&o on page " + "%s" + ".");
menu.setListBorder("&7&m▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬");
}
menu.setLinesPerPage(10);
menu.setNavigateCommand("yourcommandhere top");
menu.setCommandToRun("yourcommandhere %s");
menu.exportSorted(PaginatedAssortment.MapType.DOUBLE/LONG, page);
```
---