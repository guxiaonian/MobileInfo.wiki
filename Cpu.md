# [Cpu数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/cpu)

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

数据键|数据类型|数据解释
---|-----|---
cpuName |String|CPU名字
cpuFreq |String|CPU频率
cpuMaxFreq |String|CPU最大频率
cpuMinFreq |String|CPU最小频率
cpuHardware |String|CPU硬件名
cpuCores |String|CPU核数
cpuTemp |String|CPU温度
cpuAbi |String|CPU架构