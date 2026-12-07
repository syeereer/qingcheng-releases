# 轻秤下载与更新

轻秤是一个面向 Android 14 及以上设备的本地优先体重管理 App。

源代码仓库保持私有。本仓库只发布安装包、更新清单和更新日志。

## 当前状态

轻秤尚未发布第一个 APK。

## 下载

- Gitee Releases：`https://gitee.com/dadikaihua/qingcheng-releases/releases`
- GitHub Releases：`https://github.com/syeereer/qingcheng-releases/releases`

## App 内更新

App 会读取本仓库根目录的 `latest.json`：

1. 优先从 Gitee 获取更新清单。
2. 下载 APK 时优先使用 Gitee。
3. Gitee 不可用时切换到 GitHub。
4. 下载完成后校验版本号、包名、SHA-256 和签名证书。
5. 校验通过后打开 Android 系统安装器。

Android 要求用户最后确认一次安装，普通侧载 App 不能绕过该步骤。

## 发布规则

- 包名固定为 `com.qingcheng.app`。
- 所有版本必须使用同一份 release keystore 签名。
- 每次发布必须增加 `versionCode`。
- APK 文件名格式为 `qingcheng-<versionName>-arm64.apk`。
- APK 上传到 Gitee 和 GitHub Releases，不提交到 Git 仓库。
- 发布后更新 `latest.json`，并同时提供两个下载地址。
- API Key、签名文件、签名密码和模型配置不得进入任何仓库。

## 更新清单

`latest.json` 的结构和客户端处理规则见：

```text
UPDATE_PROTOCOL.md
```
# 轻秤下载与更新

轻秤是一个面向 Android 14 及以上设备的本地优先体重管理 App。

源代码仓库保持私有。本仓库只发布安装包、更新清单和更新日志。

## 当前状态

轻秤尚未发布第一个 APK。

## 下载

- Gitee Releases：`https://gitee.com/dadikaihua/qingcheng-releases/releases`
- GitHub Releases：`https://github.com/sy758804638-star/qingcheng-releases/releases`

## App 内更新

App 会读取本仓库根目录的 `latest.json`：

1. 优先从 Gitee 获取更新清单。
2. 下载 APK 时优先使用 Gitee。
3. Gitee 不可用时切换到 GitHub。
4. 下载完成后校验版本号、包名、SHA-256 和签名证书。
5. 校验通过后打开 Android 系统安装器。

Android 要求用户最后确认一次安装，普通侧载 App 不能绕过该步骤。

## 发布规则

- 包名固定为 `com.qingcheng.app`。
- 所有版本必须使用同一份 release keystore 签名。
- 每次发布必须增加 `versionCode`。
- APK 文件名格式为 `qingcheng-<versionName>-arm64.apk`。
- APK 上传到 Gitee 和 GitHub Releases，不提交到 Git 仓库。
- 发布后更新 `latest.json`，并同时提供两个下载地址。
- API Key、签名文件、签名密码和模型配置不得进入任何仓库。

## 更新清单

`latest.json` 的结构和客户端处理规则见：

```text
UPDATE_PROTOCOL.md
```
