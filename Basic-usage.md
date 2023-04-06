<a href="https://github.com/ZorTik/ConfigurationLib/wiki/Advanced-usage">Next Page</a>

This page serves as intro to using this library for Bukkit. If you want to make your own provider, please head up to <a href="">Custom provider</a>.

## Loading Bukkit configuration file
This code checks whether your file exists and loads the whole configuration to configuration nodes. We wiil talk about nodes below.
```java
File file = new File(getDataFolder(), "config.yml");

ConfigurationLibBukkit.prepareDataFile(file);

BukkitFileConfigurationNode config = ConfigurationLibBukkit.of(file);
```

## Nodes
Node is a representation of every entry in the configuration. By default, there are two node types:
<table>
  <thead>
    <th>Name</th>
    <th>Purpose</th>
  </thead>
  <tbody>
    <tr>
      <td>Simple</td>
      <td>Node for non-section entries. (Mainly primitives)</td>
    </tr>
    <tr>
      <td>Section</td>
      <td>Node for sections. Holds sections & primitives.</td>
    </tr>
  </tbody>
</table>

### Reading & Writing simple values
You can read&write simple values directly using one of methods below.
```java
int id = config.getSimple("id").getAsInt();

id += 5;

config.set("id", id);
config.getSimple("id").set(id);
config.getSection("anySection").set("anyKey", "anyValue");
```

Don't forget to save changes after editing! ⚠️
```java
config.save();
```

### Writing section values
If you pass whole java object to the section, all his fields including subobjects are passed to the configuration.

> To mark field as ignored, make him transient.
```java
AnyObject object = new AnyObject(1, "Hello World");
config.set("one", object);

public class AnyObject {
    private int id;
    private String name;
    private AnyObject.AnySubObject subObject = new AnyObject.AnySubObject(new Random().nextInt());

    public AnyObject(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public class AnySubObject {
        private int anyField;

        public AnySubObject(int anyField) {
            this.anyField = anyField;
        }

        public int getAnyField() {
            return anyField;
        }
    }
}
```
Result:
```java
one:
  id: 1
  name: "Hello World"
  subObject:
    anyField: 8 # Random value
```

### Writing lists of sections
You can save into configuration almost anything, even lists of sections.
```java
List<AnyObject> objects = new ArrayList<>();
objects.add(object1);
objects.add(object2);

config.set(objects);
```

### Reading/mapping section values
You can map whole sections to Java objects. Code below is example of one of the ways how to do that.
```java
AnyObject.AnySubObject subObject = config.getSection("one.subObject").map(AnySubObject.class);
int anyField = subObject.getAnyField(); // 8
```

______
### Bonus
BukkitSection has some unique features, for example built-in support for ItemStack mapping.
```java
ItemStack item = config.getSection("item").getAsItem();
```