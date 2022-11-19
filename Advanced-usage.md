> This page is under construction! ⚠️

## Custom field-node name mapping

## Custom serialization/deserialization adapters
```
config.registerAdapter(AnyObject.class, new CustomAdapter());

public class CustomAdapter implements NodeSerializer<Test.AnyObject, ConfigurationSection> {
    
    @Override
    public void serialize(NodeContext<Object, ConfigurationSection> context, Test.AnyObject object) {
        
    }
    
}
```