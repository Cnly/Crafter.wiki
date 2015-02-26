notifies
---
notifies 框架
* 轻松通知

示例
```java
// 我用这个方法来通知服务器管理员：插件启动时出错了。
// 我写出这个的原因是有时你的服务器插件太多，启动过程中的 stacktrace 太不显眼。

// 在 onEnable() 中：
public void onEnable()
{
    BootCompleteNotifier bcn = new BootCompleteNotifier(this, 2000); // 更多信息请查看 javadocs
    // 加载配置或执行其它任务
    ...
    // 最终上面的所有代码都被执行，即插件启动成功。
    bcn.cancel();
}

// 当然，上面只是一种使用的情况。
```