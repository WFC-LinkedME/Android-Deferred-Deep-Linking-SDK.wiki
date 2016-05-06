# Branch详细设计代码文档

***
#### Android实现Deep Linking方式有：
`Uri-Scheme` ：Android 4.0以下版本；由约定协议的两个App或者流量器（Chrome，Firefox，UC，QQ浏览器，百度等等）唤起App。

`AppLinks` ：Android 4.0以上版本；可以通过域名直接唤起App。

***
#### Android-Deferred-Deep-Linking-SDK工程中模块分为：

`Branch-SDK` ：实现Branch Deferred DeepLinking技术的Android SDK代码；

`Branch-SDK-TestBed`：对Branch-SDK写的测试应用；
***

## Branch-SDK详解

Branch-SDK模块中主要分为两个包

`io.branch.indexing`：Google，Apple，Bing等都支持In-App Search功能。该包中的BranchUniversalObject类主要提供sharing、deeplinking and tracking应用的相关内容。

`io.branch.referral`：主要实现Deep Linking的相应类，具体类以及功能详细叙述如下所示。


### io.branch.referral详解

`Base64`：Base64编码/解码；

`apkParser`：Parses the 'compressed' binary form of Android XML docs, such as AndroidManifest.xml, that are contained within an APK file.

`ServerRequest`：Abstract class defining the structure of a Branch Server request.

`ServerRequestActionCompleted`：The server request for Action completed event. Handles request creation and execution.