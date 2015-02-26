commands
---
The commands framework
* Create your commands without the need to worry about the checking of sender or permission
* Create your main command with subcommands quickly

e.g.
    
In class `MySubCommand`:
```java
public MySubCommand()
{
  this.setAction("sub");
  this.setPermission("perm.node");
  this.setPlayerNeeded(true); // Do this and the sender will be checked automatically
}

@Override
protected void executeCommand(CommandSender sender, String[] args)
{
  Player p = (Player)sender; // No need to check if the sender is a player!
  p.doSomething();
}
```

And in `onEnable()` method of your main class:
```java
CrafterMainCommand mainCommand = new CrafterMainCommand(this);
mainCommand.addSubcommand(new MySubCommand());
getCommand("mycmd").setExecutor(mainCommand);
```
Then it's done! When you type `/mycmd sub`, the main command will automatically
get you the subcommand with the action `sub`.

```java
// Since 1.1.0, there's a new way to use ICrafterCommand:
aCommand.setAction("action").setHelp(help).setPlayerNeeded(true)...;
```