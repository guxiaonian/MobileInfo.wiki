# [手机卡数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/simcard)

## 代码示例

```java
SimCardHelper.mobileSimInfo(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "sim1Imei":"$unknown",
    "sim2Imei":"866957032955878",
    "sim1Imsi":"460037121038284",
    "sim2Imsi":"$unknown",
    "simSlotIndex":"0",
    "meid":"A000007ADE42E2",
    "sim1ImsiOperator":"CT",
    "sim2ImsiOperator":"$unknown",
    "sim1Ready":"true",
    "sim2Ready":"false",
    "isTwoCard":"false",
    "isHaveCard":"true",
    "operator":"CT"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
sim1Imei |String|卡1IMEI|<29|:sob:|
sim2Imei |String|卡2IMEI|<29|:sob:|
sim1Imsi |String|卡1IMSI|<29|:sob:|
sim2Imsi |String|卡2IMSI|<29|:sob:|
simSlotIndex |String|有流量的卡的卡槽id|<29|:sob:|
meid |String|MEID|<29|:smile:|
sim1ImsiOperator |String|卡1运营商|<29|:sob:|
sim2ImsiOperator |String|卡2运营商|<29|:sob:|
sim1Ready |String|卡1是否激活|>=1|:smile:|
sim2Ready |String|卡2是否激活|>=1|:smile:|
isTwoCard |String|是否有两张卡|>=1|:smile:|
isHaveCard |String|是否有卡|>=1|:smile:|
operator |String|流量卡运营商|<29|:sob:|