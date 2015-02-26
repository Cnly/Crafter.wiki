commands
---
commands 框架

* 轻松创建命令，无须费心检测 sender 和权限

* 轻松创建包含子命令的主命令
  
示例
    
类 `MySubCommand` 中:
```java
public MySubCommand()
{
  this.setAction("sub");
  this.setPermission("perm.node");
  this.setPlayerNeeded(true); // 自动检查及确认 sender 是玩家
}

@Override
protected void executeCommand(CommandSender sender, String[] args)
{
  Player p = (Player)sender; // 不需要检测sender
  p.doSomething();
}
```

主类的 `onEnable()` 方法中:
```java
CrafterMainCommand mainCommand = new CrafterMainCommand(this);
mainCommand.addSubcommand(new MySubCommand());
getCommand("mycmd").setExecutor(mainCommand);
```
然后，一个主命令和一个子命令就创建好啦！当你输入`/mycmd sub`时，主命令会自动找到
action 为`sub`的子命令来执行。

```java
// 1.1.0版起，ICrafterCommand支持一种新的使用方法：
aCommand.setAction("action").setHelp(help).setPlayerNeeded(true)...;
```