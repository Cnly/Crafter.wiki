configs
---
configs 框架
* 轻松创建和管理配置和数据文件
  
示例
```java
// 下面这行会创建一个 config manager ，其会自动从jar中复制出默认文件config.yml
config = new CrafterYamlConfigManager(new File(this.getDataFolder(), "config.yml"), true, this); // “this”为 
                                                                                                 // JavaPlugin
Map<String, String> map = config.getStringMap("path"); // 其中有一些便利的方法
```
```java
// 看我如何创建一个数据文件管理器，虽然它不从jar复制出默认文件，但它会定时保存
data = new CrafterYamlConfigManager(new File(this.getDataFolder(), "data.yml"), false, this);
data.setAutoSaveInterval(this, 60); // “this”是你的JavaPlugin，“60”是以秒为单位的保存间隔
```
```java
// 1.1.0版起，有一个自动重载配置文件的方法：
@ReloadableConfig(priority = 2345, group = "group1") // 用这个注解来标注可以重载的 IConfigManager 。优先级是一个 	                                                     // int ，默认为0。优先级越高，越先被重载。
                                                     // group 用来标识该 IConfigManager 所属的组。默认为“”。
                                                     // 一个 CrafterConfigReloader 只负责一个组。
arConfig = new CrafterYamlConfigManager(new File(this.getDataFolder(), "config1.yml"), true, this);

@ReloadableConfig(group = "group2") // 这个注解的 group 为 group2 ， 不会被下面的 scr 重载。
thatConfig = new CrafterYamlConfigManager(new File(this.getDataFolder(), "thatConfig.yml"), true, this);

CrafterConfigReloader scr = new CrafterConfigReloader("group1");
scr.addClass(this); // 当 scr.doReload() 被调用时，它会在已经添加的类中找出里面所有可以重载的且属于自己负责的组的
                    // IConfigManager ，按优先级排序，并逐个执行 load() 。
                    
// 另请参见： CrafterReloadCommand 。
// 感谢 Dummyc0m 提出优先级的想法。
```
```java
// 1.1.0版起，IConfigManager支持一种新的使用方法：
aConfigManager.load().set(path, value).set(path, value).set(...)...;
```