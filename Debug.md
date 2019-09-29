# [调试数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/debug)

## 代码示例

```java
DebugHelper.getDebuggingData(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "isOpenDebug":"true",
    "isDebugVersion":"true",
    "isDebugging":"false",
    "isReadProcStatus":"false",
    "isAllowMockLocation":"false"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
isOpenDebug |String|是否开启了调试模式|>=3|:smile:|
isDebugVersion |String|是否是Debug版本|>=1|:smile:|
isDebugging |String|是否正在调试|>=1|:smile:|
isReadProcStatus |String|读取id判断是否在调试|>=1|:smile:|
isAllowMockLocation |String|是否打开位置模拟|<23|:sob:|