# [Xposed数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/xposed)

## 代码示例

```java
XposedHookHelper.checkXposedInjet(context)
```

##数据格式

### 数据信息

```json
{
    "xposedApp":"false",
    "xposedImei":"false",
    "xposedImsi":"false",
    "xposedSerial":"false",
    "xposedSsid":"false",
    "xposedMac":"false",
    "xposedAddress":"false",
    "xposedAndroidId":"false",
    "xposedLatitude":"false",
    "xposedLongitude":"false"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
xposedApp |String|是否hook了本APP|>=1|:smile:|
xposedImei |String|是否hook了IMEI|>=1|:smile:|
xposedImsi |String|是否hook了IMSI|>=1|:smile:|
xposedSerial |String|是否hook了序列号|>=1|:smile:|
xposedSsid |String|是否hook了SSID|>=1|:smile:|
xposedMac |String|是否hook了MAC地址|>=1|:smile:|
xposedAddress |String|是否hook了蓝牙地址|>=1|:smile:|
xposedAndroidId |String|是否hook了AndroidId|>=1|:smile:|
xposedLatitude |String|否hook了纬度|>=1|:smile:|
xposedLongitude |String|是否hook了经度|>=1|:smile:|