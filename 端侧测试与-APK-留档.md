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
