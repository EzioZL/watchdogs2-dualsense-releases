# 看门狗 2 × DualSense

**普通 PS5 手柄（DS5）USB 有线使用指南** · Windows x64 · 非官方测试版 v0.2.0-beta.2

[下载 WD2-DualSense.exe（72.2 MB）](https://github.com/EzioZL/watchdogs2-dualsense-releases/releases/download/v0.2.0-beta.2/WD2-DualSense.exe) · [SHA-256 校验文件](https://github.com/EzioZL/watchdogs2-dualsense-releases/releases/download/v0.2.0-beta.2/SHA256SUMS.txt) · [版本说明](https://github.com/EzioZL/watchdogs2-dualsense-releases/releases/tag/v0.2.0-beta.2)

想体验自适应扳机、跑酷震动和黑入反馈，先完成 **第 1、2 节**。想让跳跃者嘲讽、警察电台和召唤帮派的游戏原声从手柄小喇叭播放，再做 **第 3 节**。普通立体声音箱或耳机也可以用，无需购买实体 5.1 音响。

> **游戏突然无声？** 保持游戏运行，打开 Windows 音量合成器，把 **WatchDogs2** 的输出设备改回「默认」，确认系统默认是平时的音箱或耳机，保存进度后重启游戏。

**[提交问题或建议](https://github.com/EzioZL/watchdogs2-dualsense-releases/issues/new/choose)** · [查看已有反馈](https://github.com/EzioZL/watchdogs2-dualsense-releases/issues)

登录 GitHub 后选择中文模板。反馈会公开显示，建议只粘贴复现时段的相关日志，先遮盖用户名、个人路径与设备标识。请勿上传完整配置或未检查的日志。

## beta.2 更新

- 控制台采用深色玻璃面板，重绘手柄和按键，L2、R2 行程改为连续显示。
- 手感设置使用圆角滑杆和分组按钮，驾驶预设与模式测试分区显示。诊断页沿用相同样式。
- 本次更新聚焦界面。驾驶、跑酷、黑入、5.1 分流逻辑和默认参数沿用 beta.1。

**从 beta.1 升级**　先退出游戏和旧版程序，再换用新版 EXE。沿用原有设置和驱动，无需重新配置已正常工作的音频路由。[回退到 beta.1](https://github.com/EzioZL/watchdogs2-dualsense-releases/releases/tag/v0.2.0-beta.1)

已通过 168 项回放测试、窗口启动和本机 5.1 格式检查。新版仍待游戏内完整复测。

## 1. 下载和安装

| 下载项 | 谁需要 | 官方链接 |
| --- | --- | --- |
| WD2 DualSense | 所有玩家 | [单文件 EXE](https://github.com/EzioZL/watchdogs2-dualsense-releases/releases/download/v0.2.0-beta.2/WD2-DualSense.exe) |
| ViGEmBus 1.22.0 | 默认虚拟手柄需要，已经正常工作可跳过 | [安装程序 EXE](https://github.com/nefarius/ViGEmBus/releases/download/v1.22.0/ViGEmBus_1.22.0_x64_x86_arm64.exe) · [作者发布页](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) |
| VB-Audio VB-CABLE Pack46 | 只在配置游戏原声分流时需要 | [Windows 驱动 ZIP](https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack46.zip) · [厂商官网](https://vb-audio.com/Cable/) |

1. 把 **WD2-DualSense.exe** 放到自己的工具目录。已内置 .NET 和默认配置，无需放进游戏目录。GitHub 的 Source code 压缩包仅含说明。程序未签名，校验方法见文末。
2. 退出游戏和旧版引擎，运行 **ViGEmBus** 安装程序，按提示完成安装。如提示重启，请先重启。此驱动已停止维护，上表链接指向作者发布的版本。
3. Steam 玩家在「库 → 右键《看门狗 2》→ 属性 → 控制器」将本游戏的覆盖选项设为 **禁用 Steam 输入**。关闭 DS4Windows、DSX 等其他手柄映射程序，避免重复输入。直接从 Ubisoft Connect 启动的玩家可跳过 Steam 设置。

普通 DS5 准备一条支持数据传输的 USB-C 线即可，无需蓝牙配对、无线适配器或额外的手柄映射软件。防闪屏插件与本指南的手柄功能无关。

## 2. 先确认有线手柄工作正常

1. 用数据线将 DS5 直接接到电脑。首次连接等 Windows 完成设备识别。点任务栏音量图标，确认声音仍从日常使用的音箱、电视或耳机播放。**保留手柄音频设备为启用状态**，即使它的名称含有 Wireless Controller。
2. 双击 **WD2-DualSense.exe**，查看「控制台」。正常状态如下。

| 项目 | 应当看到 |
| --- | --- |
| 物理手柄 | 已连接，普通版通常显示 DualSense、PID 0CE6、OUT 48 B |
| 虚拟手柄 | DualShock 4，代表游戏接收的虚拟手柄，属于正常现象 |
| 握把音频 | 四声道就绪 |
| 5.1 原声 | 未配置（可选），只用基础功能可忽略 |

3. 在控制台点击 **通道检查（Y）**，先听提示音，再感受左右握把依次震动。等测试结束后点击 **跑酷试震（P）**。**小车试听（T）** 播放合成音，只检查手柄扬声器。
4. 保持程序运行，启动游戏。回到游戏前台后体验跑酷、驾驶和长按 L1 黑入。可在「手感设置」调整强度和驾驶预设，默认 B。测试手动模式后按 **0** 恢复自动识别。

## 3. 可选教程 · 5.1 游戏原声分流

游戏把六声道声音交给虚拟声卡，Mod 将主要声音混合到日常音箱或耳机，并把识别出的部分声音送到手柄。**只有游戏使用虚拟声卡。** 请按下面的顺序配置，先通过格式检查，再切换游戏输出。

| 设置位置 | 应选设备 |
| --- | --- |
| Windows 系统默认输出 | 平时用的音箱、电视或耳机 |
| WatchDogs2 的应用输出 | CABLE Input (VB-Audio Virtual Cable) |
| WD2-DualSense、浏览器、语音聊天等其他应用 | 默认或原有实体设备，不能占用 CABLE Input |
| DS5 手柄音频 | 保持启用，由 Mod 自动选择 |

### A. 安装 VB-CABLE

1. 退出游戏和 Mod。下载 [VB-CABLE Pack46](https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack46.zip)，右键 ZIP 选择「全部解压」。
2. 在解压目录中右键 **VBCABLE_Setup_x64.exe**，选择「以管理员身份运行」，点击 **Install Driver**，完成后重启电脑。使用基础版 VB-CABLE 即可，无需 A+B、C+D 或其他混音软件。
3. 重启后再次确认 Windows 默认输出是自己的音箱或耳机，避免安装驱动后系统自动切换。

### B. 把虚拟播放设备设为 5.1、48 kHz

1. 按 **Win + R**，输入 `mmsys.cpl` 并回车，打开「声音」。
2. 在「播放」页选中 **CABLE Input (VB-Audio Virtual Cable)**。不要选名称相近的 **CABLE In 16 Ch**，也不要把手柄或虚拟声卡设为默认设备。
3. 点左下角「配置」，选择 **5.1 环绕声**，跟随向导完成。再选中同一个 CABLE Input，打开「属性 → 高级」，选择 **6 声道、48000 Hz**，例如 24 位、48000 Hz，点击「应用」。部分系统只在配置向导显示声道数，在高级页确认 48000 Hz 即可。
4. 在「录制」页打开 **CABLE Output → 属性 → 侦听**，确保「侦听此设备」未勾选。关闭其他把虚拟声卡回放到音箱的监听功能，以免产生重复声。保存退出。

### C. 先在 Mod 里检查

连接手柄，重新打开 Mod，进入 **诊断日志 → 检查 5.1**。默认已开启分流，无需手改配置。

- **PASS** 表示中转格式就绪。日志中应有 `CABLE Input` 和 `6ch 48000 Hz`，控制台显示「就绪 · 等待游戏」。继续下一步。
- **WAIT** 时先保留游戏默认输出。检查选中的虚拟设备、5.1 布局、采样率和默认音箱。改完设备或格式后退出并重新打开 Mod。即使检查通过，游戏也要完成下面的单独设置。

### D. 只把《看门狗 2》切到 CABLE Input

1. 保持 Mod 运行，启动游戏，进入能听到音乐或环境音的场景。按 **Alt + Tab** 切回 Mod，点击「诊断日志 → Windows 音量合成器」。也可以按 **Win + R** 输入 `ms-settings:apps-volume`。
2. 在「应用」中找到 **WatchDogs2 / Watch Dogs 2**，展开该行，将它的「输出设备」改成 **CABLE Input (VB-Audio Virtual Cable)**。Windows 10 可在「应用音量和设备首选项」中修改。找不到游戏时，先让游戏实际播放声音再重新打开该页面。
3. 保留页面顶部的系统输出不变。不要改动 Ubisoft Connect、Steam 或 WD2-DualSense 的输出。保存进度，完整退出游戏，保持 Mod 运行并重新启动游戏，让游戏重新识别六声道。
4. 回到游戏，确认音箱或耳机能听到环境音。查看 Mod 控制台的「5.1 原声」，应显示 **游戏已接通**，日志中会出现 `[5.1] WD2 中转已接通`。

### E. 验证原声与日常启动

- **自动分流测试**　保持自动识别，步行时放出跳跃者，按 R2 嘲讽，两次间隔至少 4 秒。听手柄是否有小车原声、主音箱是否仍有环境音，以及嘲讽是否重复。测试时不要按 V。
- **中置试听（V）**　选一段有对白的场景，在 Mod 点击 V 并立即切回游戏。接下来 10 秒会把整个中置声道送到手柄，之后自动结束。场景没有中置内容时可能听不到声音。T 能响、检查显示 PASS 或中转接通，都不能单独证明游戏正在输出中置原声。
- **以后每次玩**　先接手柄，再开 Mod，最后启动游戏。结束时先退出游戏，再关闭 Mod。Windows 可能记住游戏的单独输出，跳过 Mod 时请先把游戏输出改回「默认」。

## 4. 常见问题

| 现象 | 优先检查 |
| --- | --- |
| 只充电或一直等待手柄 | 换一条确认能传数据的线，直接接电脑 USB 口。退出其他映射工具，重新插拔并重开 Mod。 |
| 物理手柄已连接，虚拟手柄未启用 | 确认 ViGEmBus 已安装，重启后先开 Mod，再开游戏。双重输入时复查 Steam 输入和其他映射工具。 |
| 有按键，握把不震或小喇叭无声 | 在 `mmsys.cpl` 的「播放」页检查手柄音频是否启用、是否静音，确认 Mod 显示「四声道就绪」。先测 Y 和 T，基础测试无需 VB-CABLE。 |
| 找不到 5.1 或只显示 2ch | 确认是「播放」里的 CABLE Input，检查是否误选 16 Ch 或录制端。安装驱动后重启，重新做 B、C 两步。 |
| PASS 但一直等待游戏 | 确认只有 WatchDogs2 正在向 CABLE Input 播放，其他应用移回默认输出。完全重启游戏，回到有声音的场景。 |
| T 有声，小车原声仍在音箱 | 核对「游戏已接通」，执行 E 步。若日志中前置有信号但 `centerRmsMax` 持续为 0，游戏可能仍只输出立体声。重新检查布局并重启游戏。 |
| 听到回声或两边有同一句话 | 检查 CABLE Output 的「侦听此设备」和其他混音软件。自动分流依赖声音识别，部分场景仍可能残留重复声。 |
| 想停用分流或恢复游戏声音 | 游戏运行时把 WatchDogs2 的应用输出改回「默认」，重启游戏。若要彻底关闭分流，在「手感设置 → 高级配置」中将 `[Route51]` 下的 `Enabled` 改为 `0`，保存并重启 Mod。 |

## 5. 测试范围和反馈

- 保留 DualSense Edge、Pico 2 W 和 HauteAdapter 支持。本文以普通 DS5 有线为例，普通版 USB 全流程仍待更多实机反馈。原生蓝牙不在本教程范围内。
- 程序纯外部运行，不注入游戏、不读写游戏内存。驾驶识别、摩托车 R2、切窗及下车后的扳机复位、高处叫声过滤仍需更多实测。未覆盖全部硬件组合和联机场景。
- 手柄扬声器默认增益 0.90，跳跃者嘲讽独立补偿 1.4 倍。声源可能混合，自动识别无法保证每次准确。
- 「诊断日志 → 打开数据目录」可找到 `%LOCALAPPDATA%\DS5WD2Engine` 下的配置和日志。反馈请附上手柄型号、连接方式、控制台四项状态、Y/T 测试结果和复现步骤，分享日志前遮盖个人路径。第三方许可见「诊断日志」。

**下载校验**　在 EXE 所在目录打开 PowerShell，运行 `Get-FileHash .\WD2-DualSense.exe -Algorithm SHA256`，与上方校验文件比较。

参考资料 · [ViGEmBus 作者发布说明](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) · [VB-Audio 安装说明](https://vb-audio.com/Cable/) · [微软应用音频输出排查](https://support.microsoft.com/en-us/windows/hardware/audio/fix-app-audio-not-working-while-system-sounds-work-in-windows)
