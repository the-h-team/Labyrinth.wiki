Encrypt entire objects into singular strings with `HFEncoded`
Anything object attempting encryption is expected to inherit java.io Serializable

## To String
```JAVA
String serialized = new HFEncoded(yourObjectHere).serialize();
```

## From String
```JAVA
Object o = new HFEncoded(yourStringHere).deserialize();

int i = new HFEncoded(yourStringHere).deserialize(Integer.class);
```