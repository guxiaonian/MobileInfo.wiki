# [内存数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/memory)

## 代码示例

```java
MemoryHelper.getMemoryInfo(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "ramMemoryTotal":"3.90 GB",
    "ramMemoryAvailable":"1.56 GB",
    "romMemoryAvailable":"40.22 GB",
    "romMemoryTotal":"56.30 GB",
    "sdCardMemoryAvailable":"40.20 GB",
    "sdCardMemoryTotal":"56.28 GB",
    "sdCardRealMemoryTotal":"64 GB"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
ramMemoryTotal |String|RAM全部内存|>=1|:smile:|
ramMemoryAvailable |String|RAM可用内存|>=1|:smile:|
romMemoryAvailable |String|ROM可用内存|>=1|:smile:|
romMemoryTotal |String|ROM全部内存|>=1|:smile:|
sdCardMemoryAvailable |String|内存卡可用内存|>=1|:smile:|
sdCardMemoryTotal |String|内存卡全部内存|>=1|:smile:|
sdCardRealMemoryTotal |String|内存卡真实全部内存|>=1|:smile:|