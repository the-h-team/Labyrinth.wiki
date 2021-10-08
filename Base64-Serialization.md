Encrypt entire objects into singular strings with `HFEncoded`
Anything attempting encryption is expected to inherit java.io Serializable

## To String
```JAVA
String serialized = new HFEncoded(yourObjectHere).serialize();
```

## From String
```JAVA
Object o = new HFEncoded(yourStringHere).deserialized(); // throws exception.

int i = new HFEncoded(yourStringHere).deserialize(Integer.class); // exceptions handled internally.
```