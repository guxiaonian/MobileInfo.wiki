# [多开数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/moreopen)

## 代码示例

```java
MoreOpenHelper.checkVirtual(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "checkByPrivateFilePath":"false",
    "checkByMultiApkPackageName":"false",
    "checkByHasSameUid":"false"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|----|----|------|
checkByPrivateFilePath |String|检测私有路径|>=1|:smile:|
checkByMultiApkPackageName |String|maps检测|>=1|:smile:|
checkByHasSameUid |String|ps检测|>=1|:smile:|