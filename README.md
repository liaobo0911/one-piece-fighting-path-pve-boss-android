# 《航海王热血航线》PVE BOSS 战自动化助手（Android）

这款非官方 Android 应用专为《航海王热血航线》的固定 BOSS 战设计，计划通过局部图像识别判断技能状态，按玩家编排的顺序自动连招和换人，直至战斗结束。首个验证设备为 Xiaomi 15，系统为 HyperOS 4。

**当前处于方案验证阶段，尚无可安装版本。** 进度见 [Issues](https://github.com/liaobo0911/one-piece-fighting-path-pve-boss-android/issues)。

## 第一版目标

- 在加载时手动启动，识别战斗界面后执行，出现记分界面时停止。
- 按键分别标定圆心和半径。点击圆心，仅在圆内采样，无需识别冷却数字。
- 严格按用户编排的顺序执行。冷却或图标缺失时等待，衔接时限频重试，确认释放后再推进。超时暂停并保留位置。
- 支持换人和循环，不自动走位、普攻或跳过动作。
- 采用 Kotlin、MediaProjection 和 AccessibilityService，目标为离线运行、无需 Root。性能与兼容性待真机验证。

## 使用与隐私

请遵守游戏及平台规则。自动化操作可能导致账号处罚。请勿在公开提交或 Issue 中上传私人录屏、设备标识、签名文件或密钥。

## 许可证

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)，采用 [上游许可文本](https://github.com/the-shop/mitnc)。许可范围与限制以本仓库 LICENSE 为准。
