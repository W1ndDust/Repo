## 0.0.1

- 首个版本：注入 `voicebankingd`，拦截来源为高系统版本设备、本机无法解码的个人声音 iCloud 记录（缺少 `creationDeviceName` 的旧格式条目），避免 SiriAUSP 崩溃循环与「设置 › 辅助功能 › 朗读内容 › 个人声音」一点即闪退。
