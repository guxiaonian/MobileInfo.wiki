# [摄像头数据获取](https://github.com/guxiaonian/MobileInfo/tree/master/mobilehardware/src/main/java/com/mobile/mobilehardware/camera)

## 代码示例

```java
CameraHelper.getCameraInfo(getApplicationContext())
```

## 数据格式

### 数据信息

```json
{
    "cameraInfo":[
        {
            "cameraFacing":"back",
            "cameraLevel":"limited",
            "cameraFlashInfo":"true",
            "outputFormats":[
                "raw_sensor",
                "jpeg",
                "private",
                "yuv_420_888",
                "depth16"
            ]
        }
    ]
}
```

### 具体信息

数据键|数据类型|数据解释|版本适配|预期值|
---|-----|---|----|------|
cameraInfo |JSONArray|摄像头信息|>=21|:smile:|
cameraFacing |String|摄像头的位置|>=21|:smile:|
cameraLevel |String|摄像头支持水平|>=21|:smile:|
cameraFlashInfo |String|是否有闪光灯|>=21|:smile:|
outputFormats |JSONArray|摄像头支持的格式|>=21|:smile:|