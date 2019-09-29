# [网络数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/network)

## 代码示例

```java
NetWorkHelper.mobGetMobNetWork(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "type":"WIFI",
    "networkAvailable":"true",
    "haveIntent":"false",
    "isFlightMode":"false",
    "isNFCEnabled":"true",
    "isHotspotEnabled":"false",
    "hotspotSSID":"$unknown",
    "hotspotPwd":"$unknown",
    "encryptionType":"$unknown"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
type |String|网络类型|>=1|:smile:|
networkAvailable |String|网络是否可用|>=1|:smile:|
haveIntent |String|是否开启数据流量|>=1|:smile:|
isFlightMode |String|是否是飞行模式|>=1|:smile:|
isNFCEnabled |String|NFC功能是否开启|>=1|:smile:|
isHotspotEnabled |String|是否开启热点|>=1|:smile:|
hotspotSSID |String|热点账号|<29|:sob:|
hotspotPwd |String|热点密码|<29|:sob:|
encryptionType |String|热点加密类型|<29|:sob:|