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