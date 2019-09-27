# [版本数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/band)

## 代码示例

```java
 BandHelper.mobGetBandInfo()
```

## 数据格式

### 数据信息

```json
{
    "baseBand":"21C30B323S006C000,21C30B323S006C000",
    "innerBand":"STF-AL00 8.0.0.360(C00GT)",
    "linuxBand":"$unknown"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
baseBand |String|基带版本|>=1|:smile:|
innerBand |String|内部版本|>=1|:smile:|
linuxBand |String|linux内核版本|>=1|:smile:|