# NinebotDash · 雅迪投屏适配版（Android）

把开源安卓仪表壳 [NinebotDash](https://github.com/zyfzsi/NinebotDash)（GPL-3.0）适配九号之外的**雅迪电动车**车机投屏协议，让 Android 手机也能把仪表画面投到雅迪车机屏上。

- 包名：`com.zyfzsi.ninebotdash`（沿用上游，未另起包名）
- 版本：`1.7.6-yadea`（versionCode 40），已合并上游官方 v1.7.2 (Build 35) 全部改动
- 面板规格：**4.3 / 5 / 6 / 7 寸六套**（4.3 与 6 寸各分新老款），与 iOS 雅迪版完全对齐
- 系统要求：Android 8.0+（minSdk 26），targetSdk 35
- 签名：**debug 签名**（可直接侧载；如曾安装过其他签名的 NinebotDash，请先卸载原版）

## 下载（当前 v1.2）

| 文件 | 说明 |
| --- | --- |
| [`dist/NinebotDash-Yadea-Android-v1.2-release.apk`](dist/NinebotDash-Yadea-Android-v1.2-release.apk) | 当前版本，11.1 MiB，R8 优化，debug 签名 |
| [Release v1.2](https://github.com/cqc1227/ninebotdash-yadea-android/releases/tag/v1.2) | 同版本发布页，提供直链下载 |

直链下载（无需登录，推荐分享给群友）：

```
https://github.com/cqc1227/ninebotdash-yadea-android/releases/download/v1.2/NinebotDash-Yadea-Android-v1.2-release.apk
```

```
版本    1.7.6-yadea (40)
大小    11,664,772 字节（约 11.1 MiB）
SHA-256 7c7a6219a106aa086c008ae539e9e06feecfe7b992cbc15bd3576ba5376d45b1
```

下载后建议校验：

```bash
shasum -a 256 NinebotDash-Yadea-Android-v1.2-release.apk
```

## 安装

1. 把 APK 传到手机（或手机直接点链接下载）。
2. 允许「安装未知来源应用」，点击安装。
3. 若提示「应用未安装 / 签名冲突」，说明手机里已有其他签名的 NinebotDash，先卸载旧版再装。

## 使用要点

1. 手机 **手动连接车机热点**（SSID 形如 `YADEA*`），系统 Wi-Fi 里连接即可。
2. 打开 App → 右上角设置 → **仪表尺寸** → 在弹出列表里找到「**雅迪**」分组，按车型选：
   `雅迪 4.3 寸 老款` / `雅迪 4.3 寸 新款` / `雅迪 5 寸` / `雅迪 6 寸 老款` / `雅迪 6 寸 新款` / `雅迪 7 寸`
   （顺序：4.3老 → 4.3新 → 5 → 6老 → 6新 → 7）
3. 车机地址保持默认 `192.168.7.1`（设置页「雅迪仪表地址」）。
4. 车机进入导航/投屏界面后，回到 App 点开始投屏；画面应出现在车机屏上。
5. 雅迪模式不使用九号蓝牙，无需配对 BLE，设置页会自动隐藏蓝牙相关项。

## 面板参数（全部来自 CarWithin 实车验证预设）

| App 内选项 | 推流分辨率 | JPEG 上限 | CarWithin 来源 |
| --- | --- | --- | --- |
| 雅迪 4.3 寸 老款 | 960×384 | 128 KB | `yadea-legacy.43` |
| 雅迪 4.3 寸 新款 | 480×272 | 80 KB | `yadea-dashboard.four-three` |
| 雅迪 5 寸 | 800×480 | 80 KB | `yadea-dashboard.five` |
| 雅迪 6 寸 老款 | 1200×460 | 128 KB | `yadea-legacy.six` |
| 雅迪 6 寸 新款 | 1280×640 | 80 KB | `yadea-dashboard.six` |
| 雅迪 7 寸 | 1024×600 | 80 KB | `yadea-dashboard.seven` |

**关键设计**：推流分辨率按面板配置**固定**，车机 `0x20` 回报的画布尺寸只做日志对照。因为回报值是「中间可投区」（如 5 寸回 800×384），照它推流会把画面裁掉。

## 协议实现要点

雅迪车机协议（TCP 8888 控制 + UDP 8889 视频）：

```
帧结构  "YD<" (59 44 3C) | BE32(payload+8) | cmd(1) | BE32(payloadLen) | payload | SUM8 | "KJ" (4B 4A)
校验    SUM8：从偏移 2 起累加到 payload 末字节（不是只算 payload）
CRC     CRC-16/MODBUS，多项式 0xA001，初值 0xFFFF
分片    1434 字节；JPEG 质量 72（超上限回退 64）
握手    TCP 8888 连上后 0x1F(时间同步) + 0x10(导航启动) 合并为 46 字节一次写入
```

命令字：

| 命令 | 含义 |
| --- | --- |
| `0x1F` | 心跳 / 时间同步（每 1000ms） |
| `0x10` | 导航启动（`05 9A F0 FF` + BE32(1434)） |
| `0x20` | 画布信息应答 |
| `0x12` | 视频帧（UDP 8889） |
| `0x13` | 导航结束（**非**保活帧） |

## 版本沿革

| 版本 | 状态 | 说明 |
| --- | --- | --- |
| v1.0 | 历史 | 首个安卓版本，六面板（4.3老/4.3新/5/6老/6新/7）接入雅迪协议 |
| v1.1 | 历史 | 修复车机画面停在首帧（速度一直显示 0）：推流循环改为对齐 iOS —— 只发新提交的帧、按目标 FPS 节流，避免 20–30 FPS 满速重发把车机 UDP 缓冲打满导致丢包卡帧 |
| **v1.2** | **当前** | 合并官方上游 v1.7.1 → v1.7.2 (Build 35) 全部 76 个文件改动（蓝石 BLE 控制器驱动、高德分享链接 / GPX·KML 路线导入、25 km/h 满刻度显示、渲染性能优化等），雅迪六面板与推流节流逻辑完整保留；177 个单元测试通过 |

## 源码与自行编译

本仓库只放 APK 与文档；源码改动在 NinebotDash 上游的 `AndroidApp/` 里（新增 `YadeaProtocol.kt`、`AndroidYadeaStreamer.kt` 及对应单元测试，修改 8 个文件）。编译环境与步骤见 [`docs/编译说明.md`](docs/编译说明.md)。

## 已知限制

- **实车验证进行中**：v1.1 已修复网友反馈的「车机停在首帧、速度恒 0」，如仍有异常请带 App 内「诊断日志 → 复制全部」反馈。协议逻辑与 iOS 实车验证版逐字节对齐，177 个单元测试通过。
- 车机热点必须由系统 Wi-Fi 手动连接；连上车机 Wi-Fi 后手机将短暂断网（投屏走局域网，正常）。
- **面板必须选对**：选错尺寸不会 0 帧，但画面会拉伸或被裁。
- 车机若不回 `0x20` 画布应答，会在 4 秒兜底后按所选面板尺寸推流。
- 不同车型/固件的 UDP 端口可能不同（默认 8889），需按实车日志调整。
- release 包使用 debug 签名，仅用于侧载分享，不适合上架。

## 致谢与许可

- 上游：[zyfzsi/NinebotDash](https://github.com/zyfzsi/NinebotDash)，GPL-3.0。本仓库的适配改动同样遵循 GPL-3.0。
- 雅迪协议实现参考自同作者的 CarWithin 雅迪适配（实车验证版）与 iOS 版 NinebotDash 雅迪适配。
