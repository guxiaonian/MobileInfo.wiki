# [电池数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/battery)

## 代码示例

```java
BatteryHelper.mobGetBattery(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "br":"74.0%",
    "status":"charging",
    "plugState":"usb",
    "health":"good",
    "present":"true",
    "technology":"Li-poly",
    "temperature":"33℃",
    "voltage":"4.068V",
    "power":"3100.0mAh"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
br |String|电量百分比|>=5|:smile:|
status |String|电池状态|>=5|:smile:|
plugState |String|电池充电状态|>=5|:smile:|
health |String|电池健康状况|>=5|:smile:|
present |String|是否有电池|>=5|:smile:|
technology |String|电池的技术制造|>=5|:smile:|
temperature |String|电池温度|>=5|:smile:|
voltage |String|电池电压|>=5|:smile:|
power |String|电池总电量|>=5|:smile:|