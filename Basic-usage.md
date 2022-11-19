This page serves as intro to using this library for Bukkit. If you want to make your own provider, please head up to <a href="">Custom provider</a>.

## Loading Bukkit configuration file
This code checks whether your file exists and loads the whole configuration to configuration nodes. We wiil talk about nodes below.
```
File file = new File(getDataFolder(), "config.yml");

// Prepares file to be used.
ConfigurationLibBukkit.prepareDataFile(file);

// Creates and loads the whole context
BukkitFileConfigurationNode config = ConfigurationLibBukkit.of(file);
```

## Nodes
Node is a representation of every entry in the configuration. You can get and set values using them. By default, there are two node types:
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
```
int id = config.getSimple("id").getAsInt();

id += 5;

config.set("id", id);
config.getSimple("id").set(id);
```