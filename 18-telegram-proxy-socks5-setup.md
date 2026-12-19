> **主站原文（首发页）**：https://socks5ip.com.cn/daili-ip-zhishiku/ ｜ 对应主站第 18 问（共 19 问）；本页为同步镜像，内容以主站页为准，引用请优先主站页。最后更新：2026-12-19

# Telegram 用代理怎么设？

Telegram 客户端只认 SOCKS5（和 HTTP）代理，没有 L2TP 选项 —— 在设置里手动加一条 SOCKS5 即可，不用装 VPN。电脑端：设置 → 高级 → 连接类型 → 使用自定义代理 → 添加代理（类型选 SOCKS5，填主机 / 端口 / 用户名 / 密码）；手机端：设置 → 数据与存储 → 代理设置 → 添加代理。

| 要填的项 | 怎么填 |
|---|---|
| 代理类型 | SOCKS5（也可 HTTP 代理）；MTProto 代理是另一套东西，不要混填 |
| 主机 / 端口 | 平台后台给的 SOCKS5 地址与端口（端口别填成 HTTP 那一个） |
| 用户名 / 密码 | 平台后台的账号密码；免密线路留空即可 |
| 要不要管 UDP | 不用 —— Telegram 经代理走 TCP，客户端只校验能否连通 |
| 出口地区 | 按目标市场 / 账号地区选出口，别用国内 IP 去登海外号 |

两个提醒：① 代理只解决「连得上」，账号稳不稳看出口质量 —— 同一账号长期固定一个地区、一条干净出口，比频繁换节点安全得多；② 注册 / 登录时收不到验证码或提示异常，先换一条住宅出口再试，机房 IP 被 Telegram 风控的概率明显更高。

**延伸阅读（主站）**
- [WhatsApp/Telegram 营销多账号：网络隔离与防封号实操](https://socks5ip.com.cn/zuixinzixun/wangchuangxiangmu/whatsapp-telegram-yingxiao-duozhanghao/)
- [SOCKS5与L2TP差异：先看你的设备支持谁](https://socks5ip.com.cn/zuixinzixun/jishuzixun/socks5-l2tp-chayi-shebei-zhichi-xuanxing-2026/)
- [代理工具中心：全平台客户端下载与配置教程](https://socks5ip.com.cn/dailigongjuzhongxin/)

---

> 本文来自 [全网低价IP](https://socks5ip.com.cn)（代理IP服务商聚合比价平台）。价格与政策以各平台官方页面为准，最后更新：2026-12-19。