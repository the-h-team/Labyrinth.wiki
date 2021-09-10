## **Initialize file listing**
The first step to accessing any files is going to be creation of the listing for them.
Let's start by initializing our list on our plugins start up.

```JAVA
private FileList files;

public void onEnable() {
files = FileList.search(this);
}

```

## **Creating a new file**
Now that we have our listing initialized we can start looking for files to work with.
Lets use the `test` file for now just for this tutorial, we also have the option of using either YAML or JSON formatting.
```JAVA
FileManager manager = files.get("test"); // We can add optional directory locations by adding a comma after "test"
// Can also use files.get("test", FileType.JSON);, no file type provided defaults to YAML.
```

Since this file is brand new we know it doesnt exist so lets run our check and create it.
```JAVA
if (!manager.getRoot().exists()) {
   manager.getRoot().create();
}
```

Now accessing objects from the file is as easy as:
```JAVA
ItemStack item = manager.read(c -> c.getItemStack("my-item"));
String test = manager.read(c -> c.getString("my-key"));
```
Newly introducing the `Node` system:
```JAVA
FileManager manager = files.get("test", "My/Directory");
// These nodes layed out represent the total path "start.key1" but can go as deep as you want!
Node start = manager.getRoot().getNode("start");
Node key1 = start.getNode("key1");
Object value1 = key1.get();
```

## **Copying files**
You can copy files you need from input streams, then specify output file locations.
```JAVA
public void onEnable() {

File test = new File("My/Directory");
FileManager manager = files.get("test", "My/Directory");
if (!manager.getRoot().exists()) {
    files.copyYML("test", test);
}

}
```

## **Special File Types**
Know how to parse your own data from an unprovided file type? No problem! Use our Configurable abstraction to delegate all the information!
```JAVA
// use the optional to work with custom files.
FileExtension extension = MY_EXTENSION;
CustomFileOptional optional = files.check("test", null, extension);
if (optional.isPresent()) {
	// do stuff
} else {
	// do other stuff
	files.inject(Configurable);
}

// Or get right to the chase, if no configurable provider is found for the given extension provide one!
FileManager manager = files.check("test", "My/Directory", extension).orElse(Configurable);
```