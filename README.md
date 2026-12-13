# Watch Dogs 2 × DualSense

**v0.2.0-beta.1 · Windows x64 · 非官方公开测试版**

[下载 WD2-DualSense.exe](https://github.com/EzioZL/watchdogs2-dualsense-releases/releases/download/v0.2.0-beta.1/WD2-DualSense.exe) · [SHA-256 校验文件](https://github.com/EzioZL/watchdogs2-dualsense-releases/releases/download/v0.2.0-beta.1/SHA256SUMS.txt)

只需下载 EXE。已内置 .NET 和默认配置，无需解压或复制到游戏目录。GitHub 自动生成的 Source code 压缩包只含本仓库的说明。程序未进行代码签名，可在下载目录用 PowerShell 运行 `Get-FileHash .\WD2-DualSense.exe -Algorithm SHA256` 并与校验文件比对。

## 第一次使用

1. 准备 DualSense 或 DualSense Edge。推荐 USB 数据线，也保留 Pico 2 W 和 HauteAdapter 桥接支持。握把触觉和手柄扬声器需要 Windows 识别出手柄四声道音频设备。
2. 默认虚拟 DualShock 4 需要 [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases)。已安装可跳过。关闭旧引擎和其他手柄映射工具，在 Steam 的游戏属性里禁用 Steam 输入。
3. 保持音箱或耳机为系统默认输出，连接手柄，运行 EXE。控制台确认物理手柄、虚拟手柄、握把音频后，按 Y 依次测试提示音和左右握把，按 P 试跑酷。保持程序运行，启动游戏。
4. 在「手感设置」调整扳机、震动和扬声器，驾驶默认 B。测试手动模式后按 0 恢复自动。高级配置可切换 Xbox 360 虚拟手柄，重启程序生效。

## 可选的 5.1 游戏原声

只用普通音箱玩可跳过。T 键播放合成测试音，能听到它仅说明手柄扬声器通路可用。

1. 单独安装 [VB-CABLE](https://vb-audio.com/Cable/)，把播放设备 CABLE Input 配置为 5.1、48 kHz。系统默认输出仍选实际音箱或耳机。
2. 启动程序和游戏，在 Windows 音量合成器中仅将《看门狗 2》的输出设为 CABLE Input。必要时重启游戏。通过「诊断日志」检查 5.1 格式，在游戏内使用跳跃者 R2 验证实际原声。
3. 先退出游戏再关程序。停用分流或遇到游戏无声时，将游戏输出改回默认并重启游戏。

## 本版变化和测试范围

- 新增中文控制台、实时按键和扳机显示、手感设置与诊断日志。自适应扳机、跑酷分段反馈、长按 L1 黑入松手反馈沿用实机测试参数。
- 保留跳跃者嘲讽、警察电台和召唤帮派原声分流及音箱重复声抑制。手柄扬声器总增益 0.90，跳跃者嘲讽独立补偿 1.4 倍。
- 纯外部运行，不注入游戏、不读写游戏内存。状态由输入、震动和音频推断，驾驶识别、摩托车 R2、切窗和下车后的扳机复位、高处叫声过滤仍需更多实测。未覆盖全部硬件组合和联机场景。
- 设置和本地诊断日志保存在 `%LOCALAPPDATA%\DS5WD2Engine`。反馈问题时请注明手柄、连接方式和复现步骤，分享日志前请遮盖个人路径。
- 驱动和防闪屏插件均需另行准备，程序不会自动安装。第三方许可见「诊断日志」。
