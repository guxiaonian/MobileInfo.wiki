# [hook数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/hook)

## 代码示例

```java
HookHelper.isXposedHook(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "xposedInfo":{
        "checkXposedPackage":"false",
        "checkXposedHookMethod":"false",
        "checkXposedJars":"false",
        "checkClassLoader":"false",
        "checkNativeMethod":"false",
        "checkSystem":"false",
        "checkExecLib":"false",
        "checkCheckman":"false",
        "checkXposedBridge":"false"
    },
    "substrateInfo":{
        "checkSubstratePackage":"false",
        "checkSubstrateHookMethod":"false",
        "checkSubstrateJars":"false"
    },
    "fridaInfo":{
        "checkRunningProcesses":"false",
        "checkFridaJars":"false"
    }
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
xposedInfo |JSONObject|Xposed信息|>=1|:smile:|
checkXposedPackage |String|包名检测|>=1|:smile:|
checkXposedHookMethod |String|检测调用栈中的可疑方法|>=1|:smile:|
checkXposedJars |String|检测内存中可疑的jars|>=1|:smile:|
checkClassLoader |String|检测载入Xposed工具类|>=1|:smile:|
checkNativeMethod |String|判断系统方法调用钩子|>=1|:smile:|
checkSystem |String|虚拟检测Xposed环境|>=1|:smile:|
checkExecLib |String|寻找Xposed运行库文件|>=1|:smile:|
checkCheckman |String|内核查找Xposed链接库|>=1|:smile:|
checkXposedBridge |String|环境变量特征字判断|>=1|:smile:|
substrateInfo |JSONObject|Substrate信息|>=1|:smile:|
checkSubstratePackage |String|包名检测|>=1|:smile:|
checkSubstrateHookMethod |String|检测调用栈中的可疑方法|>=1|:smile:|
checkSubstrateJars |String|检测内存中可疑的jars|>=1|:smile:|
fridaInfo |JSONObject|Frida信息|>=1|:smile:|
checkRunningProcesses |String|检测进程信息|>=1|:smile:|
checkFridaJars |String|检测内存中可疑的jars|>=1|:smile:|
