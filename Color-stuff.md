## **Default Colors**
You can find a small amount of native colors from the common module of laby.
```JAVA
DefaultColor.MANGO
DefaultColor.VELVET
DefaultColor.GALAXY
DefaultColor.RANDOM
```

Each of these objects represents that of a GradientColor object.
An object designed specifically for color creation using hexadecimal formats.

## **Useability**
So we have our colors now cool, but how do we use them? Its as easy as providing context and translating.
```JAVA
String context = "Hello jim.";
String wrapped = DefaultColor.GALAXY.context(context).translate();
```

Our text is now wrapped in our color selection.