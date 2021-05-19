# 1. String formatting
---

## **Coloring**
*The preferred method of use for color translation would involve passing a base string value into the static abuser & translating automatically based upon server versioning.*
  - Static use, codename : "The Static Abuser";
```JAVA
StringUtils.use(String text).translate() // <-- Return's color translated string. Automatically implements HEX support.
```

*For whatever reason you want to use the coloring utility manually (its wrapped internally within StringUtils no need to use this) here is how NOTE: The HEX ColorType will translate MC color codes as-well as HEX for formats ( #RRGGBB, &#RRGGBB, {#RRGGBB}, &x&r&r&g&g&b&b + gradients using <#RRGGBB></#RRGGBB> ).*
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

*Example*
```JAVA
public class TestClass {

	/**
	 * The regex to use to check contents of
	 */
	private final String REGEX;

	public TestClass(String regex) {
		this.REGEX = regex;
	}


	/**
	 * @return A new test instance picking a random key from a list.
	 */
	public static TestClass next() {
		Random r = new Random();
		List<String> TEMP = new LinkedList<>(Arrays.asList("Cakes", "Apples", "Cheese"));
		return new TestClass(TEMP.get(r.nextInt(TEMP.size())));
	}

	/**
	 * @return Checks if the given random element matches a required target with case in-sensitivity
	 */
	public boolean isValid() {
		return StringUtils.use(REGEX).containsIgnoreCase("ApPlEs");
	}


}
```

**Custom ID generation**

```JAVA

```

---