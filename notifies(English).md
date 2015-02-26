notifiers
---
The notifiers framework
* notify easily

e.g.
```java
// I use this method to notify the server admin if there's something wrong on boot.
// The reason I wrote this was that there're sometimes lots of plugins installed and you may not notice the
// stacktrace or something else gave out by the plugin when the server is booting.

// In onEnable():
public void onEnable()
{
    BootCompleteNotifier bcn = new BootCompleteNotifier(this, 2000); // See javadocs for more info
    // Now you can load config, etc.
    ...
    // Finally all code above is executed, so the boot is successful.
    bcn.cancel();
}

// Of course, you can use the notifiers in other cases.
```