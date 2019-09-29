#[信号数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/signal)

## 代码示例

```java
SignalHelper.mobGetNetRssi(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "type":"WIFI",
    "bssid":"82:2a:a8:1b:58:de",
    "ssid":"GPNL",
    "ipAddress":"192.168.1.73",
    "ipAddressIpv6":"$unknown",
    "macAddress":"D8:C7:71:E4:48:B9",
    "networkId":"93",
    "linkSpeed":"86Mbps",
    "rssi":"-53",
    "level":"4",
    "supplicantState":"COMPLETED",
    "proxy":"false",
    "proxyAddress":"$unknown",
    "proxyPort":"$unknown"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
type |String|网络类型|>=1|:smile:|
bssid |String|bssid|>=1|:smile:|
ssid |String|ssid|>=1|:smile:|
ipAddress |String|ipv4|>=1|:smile:|
ipAddressIpv6 |String|ipv6|>=1|:smile:|
macAddress |String|mac地址|<29|:sob:|
networkId |String|网络id|>=1|:smile:|
linkSpeed |String|网络速度|>=1|:smile:|
rssi |String|信号强度|>=1|:smile:|
level |String|信号等级|>=1|:smile:|
supplicantState |String|连接状态|>=1|:smile:|
proxy |String|是否开启代理|>=1|:smile:|
proxyAddress |String|代理地址|>=1|:smile:|
proxyPort |String|代理端口号