# [App信息获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/app)

## 代码示例

```java
 PackageHelper.getPackageInfo(context)
```

## 数据格式

### 数据信息

```json
{
    "appName":"MobileInfo",
    "packageName":"com.mobile.mobileinfo",
    "packageSign":"521cec5eb6984bc70f5b2a27e437b979",
    "appVersionCode":"1",
    "appVersionName":"1.0",
    "targetSdkVersion":"27",
    "minSdkVersion":"14"

}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
appName|String|app名字|>=1|:smile:|
packageName |String|app包名|>=1|:smile:|
packageSign |String|app包签名|>=1|:smile:|
appVersionCode |String|app版本号|>=1|:smile:|
appVersionName |String|app版本名|>=1|:smile:|
targetSdkVersion |String|目标系统版本号|>=4|:smile:|
minSdkVersion |String|最低系统版本号|>=24|:smile:|