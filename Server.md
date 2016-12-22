# 服务端设计规范

SDK 允许设置 baseUrl，也允许重新设置整个 url，如果选择采用 baseUrl 的方式则服务器需要能接收下列请求，如果完全重新定义 url 格式则只需要返回值符合以下规范即可

### 检查应用版本

URL 

```
GET {baseUrl}/checkVersion?appVersion=1&h5Version=0&appName=demo&os=android
```

参数含义如下：
-   `appVersion` 应用版本号，自然数
-   `h5Version` h5资源版本号，自然数
-   `appName` 应用名，用于区分不同应用
-   `os` 平台，分为 android 和 ios

返回值为 json，具体格式如下
```json
{
  "data": {
  "version": 2,
  "md5": "723911cbe7949e28163de4a614df40e9",
  "forceUpdate": false,
  "type": 0,
  "url": "http://xxx"
  }
}
```

参数含义如下：
-   `version` 版本号，配合 `type` 可以为原生版本号或 h5资源版本号
-   `md5` md5 校验码
-   `forceUpdate` 强制升级
-   `type` 0表示原生资源，1表示h5资源
-   `url` 当平台为 ios 且 type 为 0 时返回该字段，表示应用新版本在 appstore 的位置，其它场合忽略

### 下载资源

URL 

```
GET {baseUrl}/download?version=2&type=1&appName=demo&os=android
```

参数含义如下：
-   `version` 版本号，配合 `type` 可以为原生版本号或 h5资源版本号
-   `type` 0表示原生资源，1表示h5资源
-   `appName` 应用名，用于区分不同应用
-   `os` 平台，分为 android 和 ios

直接返回对应的资源文件