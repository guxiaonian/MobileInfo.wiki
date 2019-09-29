# [屏幕数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/screen)

## 代码示例

```java
ScreenHelper.mobGetMobScreen(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "densityScale":"3.0",
    "densityDpi":"480",
    "width":"1080",
    "height":"1920",
    "isScreenAuto":"false",
    "isScreenAutoChange":"false",
    "screenBrightness":"114",
    "checkHideStatusBar":"false",
    "checkHasNavigationBar":"false",
    "getStatusBarHeight":"72",
    "getNavigationBarHeight":"126",
    "isWindowNotch":"false",
    "windowNotchHeight":"0"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
densityScale |String|当前屏幕密度与标准屏幕密度的比值|>=1|:smile:|
densityDpi |String|屏幕密度|>=1|:smile:|
width |String|屏幕宽度|>=1|:smile:|
height |String|屏幕高度|>=1|:smile:|
isScreenAuto |String|亮度是否为自动调节|>=1|:smile:|
isScreenAutoChange |String|屏幕亮度|>=1|:smile:|
screenBrightness |String|屏幕是否开启自动旋转|>=1|:smile:|
checkHideStatusBar |String|是否隐藏状态栏|>=1|:smile:|
checkHasNavigationBar |String|是否显示底部导航栏|>=1|:smile:|
getStatusBarHeight |String|获取状态栏高度|>=1|:smile:|
getNavigationBarHeight |String|获取底部导航栏的高度|>=1|:smile:|
isWindowNotch |String|判断是否是刘海屏|>=1|:smile:|
windowNotchHeight |String|刘海屏的高度|>=1|:smile:|