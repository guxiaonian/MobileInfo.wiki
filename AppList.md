# [App安装列表获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/applist)

## 代码示例

```java
 ListAppHelper.mobListApp(context)
```

## 数据格式

### 数据信息

```json
[
    {
        "packageName":"com.huawei.android.tips",
        "versionName":"1.0",
        "versionCode":"1",
        "isSystem":"false"
    }
]
```
### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|-----|-------|------|
packageName |String|app包名|>=1|:smile:|
appVersionCode |String|app版本号|>=1|:smile:|
appVersionName |String|app版本名|>=1|:smile:|
isSystem |String|是否是系统app|>=1|:smile:|
