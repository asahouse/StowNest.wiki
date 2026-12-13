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
| `v0.2.0-m2.2` | Pre-release | PKG-05 二期 16 枚 SVG + PKG-06 单柜隐私 `V9` + 离线只读态完善合入后 |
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
