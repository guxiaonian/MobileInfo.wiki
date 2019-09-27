#[Cpu实时数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/block)

## 代码示例

```java
CpuInternals.getInstance().getCpuSampler().start();
CpuInternals.getInstance().getCpuSampler().getCpuRateInfoOfJSON();
CpuInternals.getInstance().getCpuSampler().stop();
```

## 数据格式

### 数据信息

```json
[
    {
        "cpu":"55%",
        "app":"45%",
        "ioWait":"0%",
        "system":"0%",
        "time":"1569580013024",
        "user":"55%"
    }
]
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
cpu|String|CPU占有率|>=1|:smile:|
app|String|APP占有率|>=1|:smile:|
ioWait|String|空闲线程占有率|>=1|:smile:|
system|String|系统占有率|>=1|:smile:|
time|String|检测时间戳|>=1|:smile:|
user|String|用户占有率|>=4|:smile:|