configs
---
The configs framework
* create and deal with config file or data file easily

e.g.
```java
// The following line creates a config manager which gets the config.yml from your
// jar automatically
config = new CrafterYamlConfigManager(new File(this.getDataFolder(), "config.yml"), true, this); // 'this' is your
                                                                                                 // JavaPlugin
Map<String, String> map = config.getStringMap("path"); // Convenient methods are included
```
```java
// Now let's create a data manager which doesn't copy anything from your jar, but
// saves regularly
data = new CrafterYamlConfigManager(new File(this.getDataFolder(), "data.yml"), false, this);
data.setAutoSaveInterval(this, 60); // where 'this' is your JavaPlugin, and '60' is the 
                                    // interval in seconds
```
```java
// Since 1.1.0, there is a new way to reload configs automatically:
@ReloadableConfig(priority = 2345, group = "group1") // Use this annotation to mark which IConfigManager should be
                                                     // reloaded automatically. The priority is an int whose
                                                     // default value is 0. The group parameter is used to mark
                                                     // the group this IConfigManager belongs to. Default: ''. A 
                                                     // CrafterConfigReloader only cares about ONE group.
                                                     // An IConfigManager with a higher priority will be reloaded 
                                                     // before those having lower priorities.
arConfig = new new CrafterYamlConfigManager(new File(this.getDataFolder(), "config1.yml"), true, this);

@ReloadableConfig(group = "group2") // This annotation's group parameter is set to 'group2' ,so it will NOT be
                                    // reloaded by the scr below.
thatConfig = new new CrafterYamlConfigManager(new File(this.getDataFolder(), "thatConfig.yml"), true, this);

CrafterConfigReloader scr = new CrafterConfigReloader("group1");
scr.addClass(this); // When scr.doReload() is called, it will search all classes added for all IConfigManagers
                    // with annotation @ReloadableConfig and annotation param group==scr's group then sort them 
                    // by priority and reload one by one.
                    
// See also: CrafterReloadCommand
// Thanks Dummyc0m for his idea of priority.
```
```java
// Since 1.1.0, there's a new way to use IConfigManager:
aConfigManager.load().set(path, value).set(path, value).set(...)...;
```