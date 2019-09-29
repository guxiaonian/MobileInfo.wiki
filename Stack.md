# [堆栈数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/stack)

## 代码示例

```java
StackSampler.getStackInfo(Thread.currentThread())
```

## 数据格式

### 数据信息

```java
dalvik.system.VMStack.getThreadStackTrace(Native Method)
    java.lang.Thread.getStackTrace(Thread.java:1720)
    com.mobile.mobilehardware.stack.StackSampler.getStackInfo(StackSampler.java:13)
    com.mobile.mobileinfo.MainActivity.onCreate(MainActivity.java:60)
    android.app.Activity.performCreate(Activity.java:7802)
    android.app.Activity.performCreate(Activity.java:7791)
    android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1306)
    android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3245)
    android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:3409)
    android.app.servertransaction.LaunchActivityItem.execute(LaunchActivityItem.java:83)
    android.app.servertransaction.TransactionExecutor.executeCallbacks(TransactionExecutor.java:135)
    android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:95)
    android.app.ActivityThread$H.handleMessage(ActivityThread.java:2016)
    android.os.Handler.dispatchMessage(Handler.java:107)
    android.os.Looper.loop(Looper.java:214)
    android.app.ActivityThread.main(ActivityThread.java:7356)
    java.lang.reflect.Method.invoke(Native Method)
    com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:492)
    com.android.internal.os.ZygoteInit.main(ZygoteInit.java:930)
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
无|String|当前线程的堆栈信息|>=1|:smile:|