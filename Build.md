# [系统Build数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/build)

## 代码示例

```java
BuildHelper.mobGetBuildInfo()
```

## 数据格式

### 数据信息

```json
{
    "board":"STF",
    "bootloader":"unknown",
    "brand":"HONOR",
    "device":"HWSTF",
    "display":"STF-AL00 8.0.0.360(C00GT)",
    "fingerprint":"HONOR/STF-AL00/HWSTF:8.0.0/HUAWEISTF-AL00/360(C00GT):user/release-keys",
    "hardware":"hi3660",
    "host":"WUH1000129106",
    "id":"HUAWEISTF-AL00",
    "manufacturer":"HUAWEI",
    "model":"STF-AL00",
    "product":"STF-AL00",
    "radio":"21C30B323S006C000,21C30B323S006C000",
    "serial":"8BN0217901012695",
    "tags":"release-keys",
    "time":"1553851883000",
    "type":"user",
    "user":"test",
    "osVersion":"HONOR/STF-AL00/HWSTF:8.0.0/HUAWEISTF-AL00/358(C00GT):user/release-keys",
    "releaseVersion":"8.0.0",
    "codeName":"$unknown",
    "incremental":"360(C00GT)",
    "sdkInt":"26",
    "previewSdkInt":"0",
    "securityPatch":"2019-04-05"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
board |String|主板名称|>=1|:smile:|
bootloader |String|系统引导程序版本号|>=8|:smile:|
brand |String|系统定制商|>=1|:smile:|
device |String|设备参数|>=1|:smile:|
display |String|显示屏参数|>=3|:smile:|
fingerprint |String|硬件名|>=1|:smile:|
hardware |String|内核命令行中的硬件名|>=8|:smile:|
host |String|host|>=1|:smile:|
id |String|标签|>=1|:smile:|
manufacturer |String|硬件厂商|>=4|:smile:|
model |String|版本|>=1|:smile:|
product |String|手机厂商|>=1|:smile:|
radio |String|无线电固件的版本字符串|>=8|:smile:|
serial |String|获取硬件序列号|>=1&&<28|:sob:|
tags |String|描述Build的标签|>=1|:smile:|
time |String|time|>=1|:smile:|
type |String|type|>=1|:smile:|
user |String|user|>=1|:smile:|
osVersion |String|os版本|>=23|:smile:|
releaseVersion |String|版本|>=1|:smile:|
codeName |String|当前开发代码名称|>=1|:smile:|
incremental |String|基础源代码控件用于表示此构建的内部值|>=1|:smile:|
sdkInt |String|SDK的版本|>=4|:smile:|
previewSdkInt |String|SDK的预览版本|>=23|:smile:|
securityPatch |String|用户可见的安全补丁程序级别|>=23|:smile:|