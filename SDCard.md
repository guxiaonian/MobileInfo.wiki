# [SDCard数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/sdcard)

## 代码示例

```java
SDCardHelper.mobGetSdCard()
```

## 数据格式

### 数据信息

```json
{
    "isSDCardEnable":"true",
    "getSDCardPath":"/storage/emulated/0"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
isSDCardEnable |String|SDCard是否可用|>=1|:smile:|
getSDCardPath |String|SDCard的路径|>=1|:smile:|