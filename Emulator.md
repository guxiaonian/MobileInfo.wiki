# [模拟器数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/emulator)

## 代码示例

```java
EmulatorHelper.mobCheckEmulator(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "checkBuild":"false",
    "checkPkg":"false",
    "checkPipes":"false",
    "checkQEmuDriverFile":"false",
    "checkHasLightSensorManager":"false",
    "checkCpuInfo":"false"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
checkBuild |String|build|>=1|:smile:|
checkPkg |String|包名修改|>=1|:smile:|
checkPipes |String|管道检测|>=1|:smile:|
checkQEmuDriverFile |String|驱动程序检测|>=1|:smile:|
checkHasLightSensorManager |String|光传感器检测|>=3|:smile:|
checkCpuInfo |String|cpu架构检测|>=1|:smile:|