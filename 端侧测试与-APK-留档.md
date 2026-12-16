# 端侧测试与 APK 留档

> 项目负责人要求：**凡模拟 / UI / 端侧测试一律在 Android 模拟器中执行，且每次测完导出 APK 作为过程记录归档。**

## 环境（本机实测）

- SDK：`%LOCALAPPDATA%\Android\Sdk`（`adb` 未在 PATH，用全路径）
- AVD：`Medium_Phone_API_37.0`
- 启动隔离建议：`emulator -avd Medium_Phone_API_37.0 -no-snapshot-save -gpu swiftshader_indirect`，跑完 `adb emu kill`

## 三层口径

| 层 | 驱动方式 | 用哪种包 | 覆盖 |
| :--- | :--- | :--- | :--- |
| 层 1 闸门（每次提交/合并必过） | `adb install -r` / `am start` / `logcat` / `screencap` / `uiautomator dump` | **签名 release APK** | 冷启动首屏、无 `FATAL`、无 `chromium: ERROR`、首屏截图 |
| 层 2 主用例（里程碑） | `adb forward` + CDP + Playwright `connectOverCDP`，复用现有 page objects | debug APK | 登录、建屋企、建空间、入库、搜索、断网、邀请与成员 RBAC |
| 层 3 按需 | Appium 2 + uiautomator2 | release/debug 均可 | 仅相机、权限弹窗、文件选择器；优先 `adb shell pm grant` 预授权绕开 |

约束：**release 包必须关闭 WebView 远程调试**（`setWebContentsDebuggingEnabled(BuildConfig.DEBUG)`，release 恒 false）——这是安全红线，所以层 2 只对 debug 包成立。签名包不能只跑层 1 就完事，里程碑另补一轮人工探索冒烟（A1 冷启动、A2 登录、A8 断网），防「debug 能跑、release 起不来」。

## 真机与 golden

真机/模拟器 GPU 与 SwiftShader 基线**不可比**，端侧 3D 只做非白屏、帧率、无 tone mapping 报错的 sanity，**不做像素比对**。

## APK 归档约定

每次测试归档 `docs/qa/artifacts/<YYYYMMDD>-<short-sha>/`：

- `app-release.apk` / `app-debug.apk`（**不入 git**）、`APK.txt`（versionName/versionCode/commit/构建命令）、`APK.sha256`
- `report.md`（用例逐条结果 + 设备信息）
- `screens/<case-id>_<step>_<ok|fail>.png`（入库）
- `logs/logcat-<case-id>.txt`（只留相关片段，单文件 <2MB）
- `devices.txt`（AVD 名、`ro.build.version.sdk`、density）

保留策略：最近 10 次或按里程碑保留。keystore 与口令不入库。

## 按处理阶段发布签名 Release APK 到 GitHub Releases

> 硬性交付规则：按处理阶段打包正式签名 Release APK 发布到 GitHub Releases（`asahouse/StowNest`），并附规范的 5 段式中文版本说明。

### 1. 阶段发版节奏与规划

| 版本 / Tag | 类型 | 触发时机与阶段范围 |
| :--- | :--- | :--- |
| `v0.2.0-m2.1` | Pre-release | PR #60 与 PR #61 合入 `master` 后立即执行；覆盖阶段三迄今 P0 核心业务闭环与 P0 可用性（A/B/C/D 组 + 启动页 + 返回键守卫）阶段里程碑交付 |
| `v0.2.0-m2.2` | Pre-release | 「搭空间」SpaceBuilder Phase B（空白家开局 + 一键示例家 + Step 1~3 向导 + 入口/权限统一 + 键盘/360dp 适配 + 数据来源标识）合入后单独发布；原 PKG-05 二期 16 枚图标 / PKG-06 单柜隐私 `V10` / 离线只读完善顺延 `v0.2.0-m2.3` |
| `v0.2.0` | Release | M2 全部收口 |
| M3 / 后续 | Release / Pre-release | 按语义化版本继续推进 |

### 2. 版本号与签名验收标准

- **版本对应**：Git Tag 与 Android `versionName` 保持对应（例如 Tag `v0.2.0-m2.1` 对应 `versionName "0.2.0-m2.1"`）。
- **单调递增**：每次对外发布的阶段构建，`versionCode` 必须**严格单调递增**，不允许复用或回退。
- **统一签名**：必须使用同一套正式发布签名（`pnpm android:assemble:release`）构建，支持在已安装版本上**同签名覆盖安装升级**（严禁缺签回落 debug key）。

### 3. 产物清单与安全红线（零容忍）

- **Release 附件白名单**：只允许上传以下两类文件：
  1. 正式签名 Release APK（建议命名 `StowNest-<tag>-android-release.apk`）
  2. `SHA256SUMS.txt`
- **严禁上传**：debug APK、keystore 文件、签名口令、测试账号密码、API 密钥或本机绝对路径。

### 4. 发布前层 1 端侧闸门（全部实测通过方可交审）

1. `apksigner verify` 校验通过（确认正式发布签名证书有效）；
2. Release 构建关闭 WebView 远程调试（`BuildConfig.DEBUG == false`），且禁止明文混合内容；
3. Android 10（API 29+）模拟器冷启动与同签名覆盖安装实测通过（无崩溃、无 `FATAL`、首屏可用）。

### 5. 中文版本说明（Release Notes）5 段式验收标准

面向项目负责人与内测/测试人员，**禁止出现内部 worker / dispatch / session ID**：

1. **① 版本定位与适用范围**：阶段目标、是否 Pre-release、`Android 10 (API 29)+`、对应 `master` SHA；
2. **② ✨ 本阶段新增功能**：按用户可感知能力分组；
3. **③ 🛠 体验优化与缺陷修复**：本阶段体验改善与缺陷修复摘要；
4. **④ ⚠️ 已知限制与待续范围**：当前版本限制与下一阶段规划；
5. **⑤ 📦 安装与校验说明**：APK 文件名、完整 SHA-256、覆盖安装提示、GitHub Compare 链接。

### 6. 分工与交付边界

- **PM 职责**：同步更新本规范页与分支规范页；在 PR 合入后组织版本号更新、正式签名打包、层 1 闸门验证、`SHA256SUMS.txt` 生成及 Release Notes 草稿拟定；就绪后将 **APK 路径与 SHA-256、层 1 实测证据、对应 `master` SHA 及 Release Notes 草稿** 交 PO 审定。
- **PO 职责**：审定后执行 GitHub 打 Tag 与 `gh release create` 对外发布（PM 不直接对外发布 Release）。

### 7. 阶段发布包与层 1 端侧闸门留档记录

#### `v0.2.0-m2.2`（Pre-release · 2026-12-16）

- **包标识与基线**：`com.stownest.app` · `versionCode 3` · `versionName 0.2.0-m2.2` · `master` 提交 `f39ce6827b7bd5a4870c899e543739ff09d519d9`（`f39ce68`）
- **发布附件清单与校验值**：
  - `StowNest-v0.2.0-m2.2-android-release.apk`：`4298354` 字节，SHA-256：`fb2779870753457b36c4792a111c0f38f173405de82c8d9a9d44e5fa50cab1ad`
  - `SHA256SUMS.txt`：`107` 字节（UTF-8 无 BOM / LF / 仅纯文件名与哈希，无本机路径），SHA-256：`9067cbcc7201cec0e44397ff4bb1339ae4fceed2c600909511da88ff39219d41`
- **正式发布证书公开信息**：同一套长期正式密钥（`CN=StowNest Release, OU=Mobile, O=StowNest, C=CN`，APK Signature Scheme v2，公开证书 SHA-256 指纹 `900e5db8cea455ffca9394afb34f41d2c648dccb7ec5725e980aaa5ecc44c8cf`）
- **层 1 端侧闸门实测结果（全部通过）**：
  - `apksigner verify --verbose --print-certs`：PASS（v2=true，指纹精确匹配）
  - 静态安全核查：`package=com.stownest.app`、`versionCode 3`、`versionName 0.2.0-m2.2`、`minSdk 29`、`targetSdk 35`；`debuggable` / `usesCleartextTraffic` 0 命中；`allowMixedContent=false`、`androidScheme=https`
  - 模拟器实测（AVD `Medium_Phone_API_37.0` / Android 17 / SDK 37 / 1080×2400 / WebView 145.0.7632.218）：冷启动 `Status: ok`（TotalTime 688ms）、`pidof` 存活、logcat 致命崩溃 0、`webview_devtools_remote` 0 命中、WebView 正常挂载且截图非单色（976 色）
  - 同签名覆盖升级：先安装 `v0.2.0-m2.1` 正式包（`e43cf93d…`），不卸载 `adb install -r` 本版 → `Success`，`versionCode 2→3`、`firstInstallTime` 不变、`lastUpdateTime` 更新，升级后冷启动存活、0 致命崩溃、`webview_devtools_remote` 0 命中；测毕干净退出
- **层 2 端侧冒烟（release 口径）**：A1 冷启动、A2 登录、E0-B 空家、E0-C 空房间、**E0-A 无屋企态转绿**（CTA 可点 → 新建首个屋企 → 实时同步恢复）、一键加载示例家、Step 1~3 主链路、重启持久化、升级保留状态全部 PASS（全程 0 致命崩溃、0 devtools）。
- **说明**：「搭空间」SpaceBuilder 独立前置版本；含注册默认空白家、`layoutSource` 数据来源标识（`V9`）、创建家具 `rotationY` 与 `wall_cabinet` 默认高度修正。

#### `v0.2.0-m2.1`（Pre-release · 2026-12-13）

- **包标识与基线**：`com.stownest.app` · `versionCode 2` · `versionName 0.2.0-m2.1` · `master` 提交 `71ed2435285edaa243c9ef982681156bb35bb59b`（`71ed243`）
- **发布附件清单与校验值**：
  - `StowNest-v0.2.0-m2.1-android-release.apk`：`4277053` 字节，SHA-256：`e43cf93d4ac3a1fc123fca811c8395cff86c5256eb88af3de98334a951bddee2`
  - `SHA256SUMS.txt`：`107` 字节（UTF-8 无 BOM / LF / 无本机路径），SHA-256：`849529b31d1e3de61906932f89b972954ef57920d753bb04f4d1bd391af5945f`
- **正式发布证书公开信息**（长期正式密钥，无口令/私钥信息）：
  - DN：`CN=StowNest Release, OU=Mobile, O=StowNest, C=CN` · RSA 4096（`SHA384withRSA`，有效期 `2026-12-13` ~ `2054-04-30`）· APK Signature Scheme v2
  - 公开证书 SHA-256 指纹：`900e5db8cea455ffca9394afb34f41d2c648dccb7ec5725e980aaa5ecc44c8cf`（`90:0E:5D:B8:CE:A4:55:FF:CA:93:94:AF:B3:4F:41:D2:C6:48:DC:CB:7E:C5:72:5E:98:0A:AA:5E:CC:44:C8:CF`）
- **层 1 端侧闸门实测结果（全部通过）**：
  - `apksigner verify --verbose --print-certs`：PASS（v2 scheme=true，证书指纹精确匹配）
  - 静态安全核查：`aapt2 dump badging` / `AndroidManifest.xml` 确认 `minSdkVersion=29` / `targetSdkVersion=35`、`debuggable` 0 命中、`usesCleartextTraffic` 0 命中；`assets/capacitor.config.json` 确认 `android.allowMixedContent=false`、`server.androidScheme=https` 且无开发代理 `server.url`
  - 模拟器实测（AVD `Medium_Phone_API_37.0` / Android API 37；主选 `StowNest_API36_google` 加载旧快照持续 offline 超时后按预案切换备选）：
    - 全新安装冷启动：`Status: ok`、`pidof` 存活、`logcat` 0 致命崩溃、`/proc/net/unix` 中 `webview_devtools_remote` 0 命中、UI 树 WebView 正常挂载且首屏截图非单色（`1080×2400`，86 种 RGB 色彩 / 85.44% 非纯黑纯白像素）；
    - 同签名覆盖安装（不卸载直接 `adb install -r`）：`Success`，`firstInstallTime` 保持不变（`2026-12-13 02:28:23`）、`lastUpdateTime` 更新（`2026-12-13 02:28:49`），`am force-stop` 后冷重启存活、0 致命崩溃且 `webview_devtools_remote` 仍为 0 命中；测毕模拟器干净退出。
