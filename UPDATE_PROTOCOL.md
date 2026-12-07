# 轻秤公开发布与更新协议

## 更新源

公开更新清单使用两个源：

```text
Primary:
https://gitee.com/dadikaihua/qingcheng-releases/raw/main/latest.json

Fallback:
https://raw.githubusercontent.com/syeereer/qingcheng-releases/main/latest.json
```

App 按顺序请求清单。第一个成功且通过 JSON 校验的响应生效。

## 清单格式

```json
{
  "schemaVersion": 1,
  "published": true,
  "versionCode": 2,
  "versionName": "0.2.0",
  "minSupportedVersionCode": 1,
  "publishedAt": "2026-12-20T10:00:00+08:00",
  "releaseNotes": "增加步数、运动记录和每日消耗调整",
  "sha256": "64位小写SHA256",
  "apkUrls": [
    "https://gitee.com/dadikaihua/qingcheng-releases/releases/download/v0.2.0/qingcheng-0.2.0-arm64.apk",
    "https://github.com/syeereer/qingcheng-releases/releases/download/v0.2.0/qingcheng-0.2.0-arm64.apk"
  ]
}
```

`published=false` 表示当前没有可安装版本，App 不展示更新。

## 客户端规则

- 当前 `versionCode >= versionCode` 时不提示更新。
- `versionCode < minSupportedVersionCode` 时可要求强制更新。
- `schemaVersion` 不支持时忽略该清单。
- APK 地址必须使用 HTTPS。
- 按 `apkUrls` 顺序尝试；连接超时或 HTTP 非 2xx 时切换下一个。
- 下载支持断点续传和进度展示。
- 安装前必须依次校验：
  - `applicationId == com.qingcheng.app`
  - APK `versionCode == manifest.versionCode`
  - APK SHA-256 与清单一致
  - APK 签名证书与当前安装包一致
- 拒绝版本降级。
- 刷新频率最多每天一次；用户手动点击“检查更新”不受频率限制。

## 发布步骤

1. 递增 Android `versionCode` 和 `versionName`。
2. 使用固定 release keystore 构建 arm64 APK。
3. 计算 APK SHA-256。
4. 在 Gitee 创建 `v<versionName>` Release 并上传 APK。
5. 在 GitHub 创建相同标签的 Release 并上传同一个 APK。
6. 更新 `latest.json`，写入两个 HTTPS 下载地址。
7. 提交并推送本仓库。
8. 用已安装的上一版本测试检查、下载、校验和覆盖安装。

## 安全边界

- 公开下载仓库不包含源码、API Key、签名文件或签名密码。
- 即使清单托管平台被篡改，Android 仍会拒绝证书不一致的 APK。
- App 内固定允许的签名证书摘要，不根据清单动态接受新证书。
# 轻秤公开发布与更新协议

## 更新源

公开更新清单使用两个源：

```text
Primary:
https://gitee.com/dadikaihua/qingcheng-releases/raw/main/latest.json

Fallback:
https://raw.githubusercontent.com/sy758804638-star/qingcheng-releases/main/latest.json
```

App 按顺序请求清单。第一个成功且通过 JSON 校验的响应生效。

## 清单格式

```json
{
  "schemaVersion": 1,
  "published": true,
  "versionCode": 2,
  "versionName": "0.2.0",
  "minSupportedVersionCode": 1,
  "publishedAt": "2026-12-20T10:00:00+08:00",
  "releaseNotes": "增加步数、运动记录和每日消耗调整",
  "sha256": "64位小写SHA256",
  "apkUrls": [
    "https://gitee.com/dadikaihua/qingcheng-releases/releases/download/v0.2.0/qingcheng-0.2.0-arm64.apk",
    "https://github.com/sy758804638-star/qingcheng-releases/releases/download/v0.2.0/qingcheng-0.2.0-arm64.apk"
  ]
}
```

`published=false` 表示当前没有可安装版本，App 不展示更新。

## 客户端规则

- 当前 `versionCode >= versionCode` 时不提示更新。
- `versionCode < minSupportedVersionCode` 时可要求强制更新。
- `schemaVersion` 不支持时忽略该清单。
- APK 地址必须使用 HTTPS。
- 按 `apkUrls` 顺序尝试；连接超时或 HTTP 非 2xx 时切换下一个。
- 下载支持断点续传和进度展示。
- 安装前必须依次校验：
  - `applicationId == com.qingcheng.app`
  - APK `versionCode == manifest.versionCode`
  - APK SHA-256 与清单一致
  - APK 签名证书与当前安装包一致
- 拒绝版本降级。
- 刷新频率最多每天一次；用户手动点击“检查更新”不受频率限制。

## 发布步骤

1. 递增 Android `versionCode` 和 `versionName`。
2. 使用固定 release keystore 构建 arm64 APK。
3. 计算 APK SHA-256。
4. 在 Gitee 创建 `v<versionName>` Release 并上传 APK。
5. 在 GitHub 创建相同标签的 Release 并上传同一个 APK。
6. 更新 `latest.json`，写入两个 HTTPS 下载地址。
7. 提交并推送本仓库。
8. 用已安装的上一版本测试检查、下载、校验和覆盖安装。

## 安全边界

- 公开下载仓库不包含源码、API Key、签名文件或签名密码。
- 即使清单托管平台被篡改，Android 仍会拒绝证书不一致的 APK。
- App 内固定允许的签名证书摘要，不根据清单动态接受新证书。
