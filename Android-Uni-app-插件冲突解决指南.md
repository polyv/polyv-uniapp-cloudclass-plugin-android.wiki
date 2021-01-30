## 前言

> 以下内容仅适用于Android 平台的uni-app插件集成问题。

目前已知Polyv提供的uni-app原生插件，会与官方的`VideoPlayer（视频播放）`、`Payment（支付）`产生冲突，导致云打包失败。开发者如果必须同时集成，可以按以下解决方案，处理冲突问题。
此外，**为了避免SDK版本更新而解决方案过时，强烈建议开发者云打包处理成功后，校验运行冲突的插件与Polyv插件是否使用正常。**

---

## 1. VideoPlayer 冲突解决

由于Polyv Uni-app 视频模块使用的 Ijkplayer 播放器开源库，与uni-app官方插件 VideoPlayer 模块一样，所以在同时集成时会遇到**Ijkplayer 冲突** 。开发者可按以下步骤处理后解决此问题。


### 1.1 处理 Polyv 模块
在插件市场中找到 Polyv 的插件，点击【下载 or 离线打包】，解压到 uni-app 应用的nativeplugins目录中，删除android/libs/下的 ijkplayer-xxx.jar 两个文件。

> 如果是云直播0.0.3以下插件，请打开`nativeplugins/PLV-CloudUniPlugin/package.json`文件，找到ijkplayer依赖删除。（后续已更新为离线文件，直接删除文件即可）
>
> "dependencies": [
> //....
> 
>    "com.github.bumptech.glide:okhttp3-integration:4.9.0",
> 
>    "tv.danmaku.ijk.media:ijkplayer-java:0.8.4",//<==删除该行
> 
>    "tv.danmaku.ijk.media:ijkplayer-exo:0.8.4",//<==删除该行
> 
>    "com.github.ctiao:DanmakuFlameMaster:0.9.25",//<==SDK3.0可能还会云打包失败，需要把这行也删除
> 
>    "com.squareup.retrofit2:retrofit:2.4.0",
> 	//..省略
> ]

### 1.2 处理 VideoPlay 插件
#### 1.2.1 
根据集成的版本下载Android 离线SDK：https://nativesupport.dcloud.net.cn/AppDocs/download/android

#### 1.2.2 
根据官方文档[VideoPlay](https://nativesupport.dcloud.net.cn/AppDocs/usemodule/androidModuleConfig/others?id=videoplayer%ef%bc%88%e8%a7%86%e9%a2%91%e6%92%ad%e6%94%be%ef%bc%89)需要引入工程的aar文件说明，找到SDK下的两个文件。

|   路径   |                      文件                       |
| :------: | :---------------------------------------------: |
| SDK/libs | media-release.aar、weex_videoplayer-release.aar |



#### 1.2.3 
将`media-release.aar`文件后缀名改为zip，**使用压缩工具直接删除 jni/<cpu架构>/libijkxxx.so的文件。注意各个架构的都要删除。删除完成后重新将后缀名改回aar。**

### 1.3. 本地插件云打包
将第二步中处理后的两个aar文件，复制到下载下来的 polyv 插件的 nativeplugins/PLV_<插件名称>/android 目录下。与其他aar文件同级。
根据本地插件云打包教程，选择Polyv本地插件，**取消勾选 VideoPlay 插件，进行云打包。**
官方文档请参考：https://ask.dcloud.net.cn/article/35412


---

## 2. Payment 冲突解决

由于Polyv Uni-app 视频模块使用了 Httpdns，与同属阿里系的支付宝产生了[utdid冲突](https://help.aliyun.com/knowledge_detail/39984.html)。

### 2.1 处理 Polyv 模块

在插件市场中找到 Polyv 的插件，点击【下载 or 离线打包】，解压到 uni-app 应用的nativeplugins目录中，删除android/libs/下的` alicloud-android-utdid-<version>.jar `文件。

### 2.2 本地插件云打包
根据本地插件云打包教程，重新进行云打包。官方文档请参考：https://ask.dcloud.net.cn/article/35412
