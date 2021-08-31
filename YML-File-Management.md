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
Lets use the `test` file for now just for this tutorial.
```JAVA
FileManager manager = files.find("test"); // We can add optional directory locations by adding a comma after "test"
```

Since this file is brand new we know it doesnt exist so lets run our check and create it.
```JAVA
if (!manager.exists()) {
   manager.create();
}
```

Now accessing objects from the file is as easy as:
```JAVA
ItemStack item = manager.readValue(file -> (ItemStack)file.get("my-item"));
String test = manager.readValue(file -> file.getString("my-key"));
```

## **Copying files**
You can copy files you need from input streams, then specify output file locations.
```JAVA
public void onEnable() {

File test = new File("My/Directory");
FileManager manager = files.find("Test", "My/Directory");
if (!manager.exists()) {
    InputStream stream = getResource("Test.yml");
    files.copyYML(stream, test);
}

}
```