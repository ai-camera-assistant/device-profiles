# device-profiles — 相机机型适配表

**一台相机 = 一份 JSON。** 这里收集各品牌/机型的协议适配信息（传输方式、属性码、步进操作、EXIF 标签、注意事项）。
任何做「AI 相机助手 / 相机遥控」的人都可以直接读这些 JSON，不用再从头逆向一遍。

当前收录：

| 文件 | 品牌 | 机型 | 固件 | 状态 |
|---|---|---|---|---|
| [profiles/fujifilm-x-t5.json](profiles/fujifilm-x-t5.json) | Fujifilm | X-T5 | 4.31 | ✅ hardware 验证 |

## 怎么加一个新机型

1. 复制一份 `profiles/<brand>-<model>.json`（或从空模板开始）
2. 按 [schema/device-profile.schema.json](schema/device-profile.schema.json) 填
3. 开 PR。**没有验证过的字段请标 `level: "untested"`，不要猜**

## schema 速览

- `transports` — BLE / WiFi PTP-IP / USB PTP 的连接方式与坑
- `properties` — PTP 属性：`code` `name` `unit` `range` `writable` `notes`
- `step_ops` — 步进操作（如 `902C` 快门）
- `exif_makernote` — 从原片 EXIF 读画质设置的标签
- `pitfalls` — 该机型特有的坑

## 相关

- 旗舰实现：[ai-camera-assistant/fuji-ai-assistant](https://github.com/ai-camera-assistant/fuji-ai-assistant)（Fujifilm X-T5 · Android）
- 导航：[ai-camera-assistant/awesome-ai-camera](https://github.com/ai-camera-assistant/awesome-ai-camera)

## 许可

PolyForm Noncommercial 1.0.0（同主仓库）。不要放任何个人凭据（热点密码、序列号等）。
