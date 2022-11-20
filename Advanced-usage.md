<a href="https://github.com/ZorTik/ConfigurationLib/wiki/Custom-configuration-provider">Next Page</a>

> This page is under construction! ⚠️

## Custom field-node name mapping

## Custom serialization/deserialization adapters
```
public class CustomAdapter implements NodeSerializer<Test.AnyObject, ConfigurationSection> {
    
    @Override
    public void serialize(NodeContext<Object, ConfigurationSection> context, Test.AnyObject object) {
        
    }
    
}

config.registerAdapter(AnyObject.class, new CustomAdapter());
```