# [音量数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/audio)

## 代码示例

```java
 AudioHelper.mobGetMobAudio(context)
```

## 数据格式

### 数据信息

```json
{
    "maxVoiceCall":"15",
    "minVoiceCall":"0",
    "currentVoiceCall":"1",
    "maxSystem":"15",
    "minSystem":"0",
    "currentSystem":"0",
    "maxRing":"15",
    "minRing":"0",
    "currentRing":"0",
    "maxMusic":"15",
    "minMusic":"0",
    "currentMusic":"2",
    "maxAlarm":"15",
    "minAlarm":"0",
    "currentAlarm":"2",
    "maxNotifications":"15",
    "minNotifications":"0",
    "currentNotifications":"0",
    "maxAccessibility":"15",
    "minAccessibility":"0",
    "currentAccessibility":"2",
    "maxDTMF":"15",
    "minDTMF":"0",
    "currentDTMF":"0"
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|-----|-----|
maxVoiceCall |String|最大通话音量|>=1|:smile:|
minVoiceCall|String|最小通话音量|>=28|:smile:|
currentVoiceCall |String|当前通话音量|>=1|:smile:|
maxSystem |String|最大系统音量|>=1|:smile:|
minSystem |String|最小系统音量|>=28|:smile:|
currentSystem |String|当前系统音量|>=1|:smile:|
maxRing |String|最大铃声音量|>=1|:smile:|
minRing |String|最小铃声音量|>=28|:smile:|
currentRing |String|当前铃声音量|>=1|:smile:|
maxMusic |String|最大音乐音量|>=1|:smile:|
minMusic |String|最小音乐音量|>=28|:smile:|
currentMusic |String|当前音乐音量|>=1|:smile:|
maxAlarm |String|最大警铃音量|>=1|:smile:|
minAlarm |String|最小警铃音量|>=28|:smile:|
currentAlarm |String|当前警铃音量|>=1|:smile:|
maxNotifications |String|最大通知栏提示音量|>=3|:smile:|
minNotifications|String|最小通知栏提示音量|>=28|:smile:|
currentNotifications |String|当前通知栏提示音量|>=3|:smile:|
maxAccessibility |String|最大辅助功能提示音量|>=26|:smile:|
minAccessibility|String|最小辅助功能提示音量|>=28|:smile:|
currentAccessibility |String|当前辅助功能提示音量|>=26|:smile:|
maxDTMF|String|最大拨号键音量|>=5|:smile:|
minDTMF|String|最小拨号键音量|>=28|:smile:|
currentDTMF |String|当前拨号键音量|>=5|:smile:|
