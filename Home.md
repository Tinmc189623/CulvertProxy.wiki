# CulvertProxy Wiki

<img src="assets/culvertproxy-icon.png" width="72" alt="CulvertProxy">

CulvertProxy 是 Nexsteaduser 的 Windows 11 进程级代理客户端。它在 Winsock 层接管应用的 TCP 连接，按进程、域名、IP 和端口分流到 SOCKS5 / HTTP 上游，并把 DNS、链路伪装和失败关闭放在同一套规则里。

**当前版本：v1.0.2**  
**运行平台：Windows 11 24H2（26100）或更高，x64**

[下载最新版](https://github.com/Tinmc189623/CulvertProxy/releases/latest) · [在线主页](https://tinmc189623.github.io/CulvertProxy/) · [源码](https://github.com/Tinmc189623/CulvertProxy) · [安全策略](https://github.com/Tinmc189623/CulvertProxy/blob/main/SECURITY.md)

## 从这里开始

- [[Installation]]：安装、首次运行、数据目录与卸载
- [[Interception]]：透明接管做了什么，不做什么
- [[Routing]]：规则、策略与失败关闭
- [[Upstreams]]：SOCKS5 / HTTP、TLS、多跳与健康度
- [[DNS]]：DoH、本地 DNS、fake-IP 与泄漏边界
- [[CLI]]：无界面运行与诊断命令
- [[Troubleshooting]]：常见故障与检查顺序
- [[Security]]：安全边界、报告渠道与加固建议
- [[Development]]：构建、测试、冒烟与贡献流程

## 项目状态

- 66 个单元与集成测试
- 原生注入冒烟覆盖宽字符 DNS、IPv6 fake-IP、`.NET` 异步 `ConnectEx` 与关闭接管后的回退
- 首次启动配置向导，设置页可重新运行
- MCP stdio 服务与 CLI 控制接口
- GitHub Actions 构建测试，CodeQL 扫描 C#，Dependabot 与 dependency-review 跟踪依赖
- `main` 禁止强制推送与删除，合并需要 `windows` 与依赖审查检查通过
- Apache-2.0 许可证

## 设计边界

CulvertProxy 没有内核驱动。它只接管当前会话的 x64 用户进程，不做系统级强制接管、透明 UDP 重定向或进程创建前注入。发往 fake-IP 的 QUIC 会被阻断，以促使应用回落 TCP。强伪装传输可以交给上游的 sing-box 或 Xray。

失败关闭是默认的安全取向：代理决策找不到可用策略或全部链路失败时断开，不把真实地址暴露出去。
