locales
---
locales 框架
* 轻松管理多语言环境

示例
```java
// 来创建一个语言环境为“zh_CN”的 locale manager ：
locale = new CrafterLocaleManager("zh_CN", this.getDataFolder(), true, this); // “true”使其自动从jar中复制
                                                                              // /locales/zh_CN.yml 到 
                                                                              // this.getDataFolder()
                                                                              // “this” 为 JavaPlugin
String localizedString = locale.getLocalizedString("msg1");
```