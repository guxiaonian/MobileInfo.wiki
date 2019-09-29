# [CPU数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/cpu)

## 代码示例

```java
CpuHelper.mobGetCpuInfo()
```

## 数据格式

```json
{
    "cpuName":"0",
    "cpuFreq":"1844000KHZ",
    "cpuMaxFreq":"1844000KHZ",
    "cpuMinFreq":"533000KHZ",
    "cpuHardware":"hi3660",
    "cpuCores":"8",
    "cpuTemp":"36℃",
    "cpuAbi":"arm64-v8a,armeabi-v7a,armeabi"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
cpuName |String|CPU名字|>=1|:smile:|
cpuFreq |String|CPU频率|>=1|:smile:|
cpuMaxFreq |String|CPU最大频率|>=1|:smile:|
cpuMinFreq |String|CPU最小频率|>=1|:smile:|
cpuHardware |String|CPU硬件名|>=1|:smile:|
cpuCores |String|CPU核数|>=1|:smile:|
cpuTemp |String|CPU温度|>=1|:smile:|
cpuAbi |String|CPU架构|>=1|:smile:|