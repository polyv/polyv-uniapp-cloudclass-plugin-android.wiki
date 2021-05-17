# 重要更新：
- 自云点播 0.1.0 起 Android端已经解决和VideoPlayer和Payment的云打包冲突问题。此外集成云点播v0.1.0+插件必须同时集成[Polyv播放器插件-Android](https://ext.dcloud.net.cn/plugin?id=4798)
- 自云直播 0.1.0 起 Android端已经解决和VideoPlayer和Payment的云打包冲突问题。此外集成云直播v0.1.0+插件必须同时集成[Polyv播放器插件-Android](https://ext.dcloud.net.cn/plugin?id=4798)
若单独使用云直播时，还需要另外绑定集成[Polyv弹幕库插件-Android插件](https://ext.dcloud.net.cn/plugin?id=4947)，缺少此插件将会运行失败。如果同时集成了官方的 VideoPlayer 则不需要集成Polyv弹幕库插件-Android，否则将云打包失败。



## 前言

> 1. 以下内容仅适用于Android 平台的uni-app插件集成问题
> 2. 本文基于uni-app SDK 3.0.5 测试撰写。

~~目前已知Polyv提供的uni-app原生插件，会与官方的`VideoPlayer（视频播放）`、`Payment（支付-支付宝）`产生冲突，导致云打包失败。开发者如果必须同时集成，可以按以下解决方案，处理冲突问题。**为了避免SDK版本更新而解决方案过时，强烈建议开发者处理成功后，校验运行冲突的插件与Polyv插件是否使用正常。**~~

---

## 1. VideoPlayer 冲突解决 [仅限离线工程]

由于Polyv Uni-app 视频模块使用的 Ijkplayer 播放器开源库，与uni-app官方插件 VideoPlayer 模块一样，所以在同时集成时会遇到Ijkplayer 冲突。且uni-app官方插件并不提供修改方案，云打包时强制使用了云端的aar，离线化修改的aar不能应用生效。**故此并不提供与VideoPlayer云打包的兼容方案，仅在此提供离线工程打包方案。**

### 1.1 运行离线工程
安装AndroidStudio，配置环境，运行离线工程。运行正常后，按照离线工程说明，进行资源引入，SDK更新等操作。

建议开发者先运行Demo工程，配置好基本开发环境运行正常后，再按下文开始修改集成。

离线工程项目：[云直播插件离线工程说明与下载](https://github.com/polyv/polyv-uniapp-cloudclass-plugin-android)、[云点播插件离线工程说明与下载](https://github.com/polyv/polyv-uniapp-vod-plugin-android)
官方参考教程：[uni-app原生插件集成指南](https://nativesupport.dcloud.net.cn/NativePlugin/offline_package/android)

- 云直播

如果是云直播插件，打开 `app/build.gradle` 文件，注释掉 ijkplayer 和 DanmakuFlameMaster 的使用

```groovy
//------  以下为polyv插件开发添加的  ----------------------
//...省略

//可能会与VideoPlayer插件冲突，需要注释
    //implementation 'com.github.ctiao:DanmakuFlameMaster:0.9.25'
    //implementation 'tv.danmaku.ijk.media:ijkplayer-java:0.8.4'
    
//...省略
```

- 云点播

如果是云点播插件，打开`uniplugin_plvvod/libs`，删除 `ijkplayer-java-0.8.8.jar` 这个文件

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

### 1.3. 集成
将第二步中处理后的两个aar文件，复制到离线工程的 app/libs 目录下，运行离线工程。此时工程生成的apk将支持VideoPlayer与polyv插件同时使用。




---

## 2. Payment 冲突解决

由于Polyv Uni-app 视频模块使用了 Httpdns，与同属阿里系的支付宝产生了[utdid冲突](https://help.aliyun.com/knowledge_detail/39984.html)。

### 2.1 本地插件云打包方案

#### 2.1.1 处理 Polyv 模块

在插件市场中找到 Polyv 的插件，点击【下载 or 离线打包】，解压到 uni-app 应用的nativeplugins目录中，删除android/libs/下的` alicloud-android-utdid-<version>.jar `文件。

#### 2.1.2 本地插件云打包

根据本地插件云打包教程，重新进行云打包。官方文档请参考：https://ask.dcloud.net.cn/article/35412



### 2.2 离线工程集成方案

除云打包方案外，这里另外提供离线集成方案。

#### 2.2.1 polyv 模块处理

- 云直播工程

打开离线工程的 uniplugin_cloudlcass/libs 目录，找到 alicloud-android-utdid-1.1.5.4.jar 文件，删除。

- 云点播工程

打开离线工程的 uniplugin_plvvod/libs 目录，找到 utdid4all-1.1.5.3_proguard.jar 文件，删除。

#### 2.2.2 支付模块

根据集成的版本下载Android 离线SDK：https://nativesupport.dcloud.net.cn/AppDocs/download/android

按照[官方文档](https://nativesupport.dcloud.net.cn/AppDocs/usemodule/androidModuleConfig/pay?id=%e6%94%af%e4%bb%98%e5%ae%9d)提示，下载对应的jar文件，复制到离线工程的 app/libs 目录下。并修改工程配置：https://nativesupport.dcloud.net.cn/AppDocs/usemodule/androidModuleConfig/pay?id=%e6%94%af%e4%bb%98%e5%ae%9d