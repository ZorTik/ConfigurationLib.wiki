This page serves as intro to using this library for Bukkit. If you want to make your own provider, please head up to <a href="">Custom provider</a>.

## Loading configuration file
This code checks whether your file exists and loads the whole configuration to configuration nodes. We wiil talk about nodes below.
```
File file = new File(getDataFolder(), "config.yml");

// Prepares file to be used.
ConfigurationLibBukkit.prepareDataFile(file);

// Creates and loads the whole context
BukkitFileConfigurationNode config = ConfigurationLibBukkit.of(file);
```