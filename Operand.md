# Operand Table

### WTF is this 🌚
Operand Table (__Hashtable<Integer, String>__) is designed to store Strings(and serialized Objetcs)

Every EM File should have one Operand table

this Strings could be loaded in VM execution

_loadObj \<optrid\>_ Loads a string

_loadObj (-)\<optrid\>_ Loads a serialized Object (Min Compiler won't use this feature)

### OptrTable class

```java
public abstract class OptrTable {
  public Hashtable<Integer, String> value;

  //:) ...
}
```
