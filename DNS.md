# DNS 与 fake-IP

CulvertProxy 有三条解析路径：注入层 fake-IP、本地 DNS + fake-IP、引擎 DoH / 系统解析。

## 解析方式

- **系统解析**：使用 Windows 当前 DNS 设置
- **DoH**：向配置的 HTTPS 端点发送 DNS over HTTPS 查询
- **DoH 走代理**：DoH 请求也经过上游链路，避免本地网络看到查询内容
- **静态 hosts**：在 Query 与 Resolve 两个入口生效，优先于 DoH
- **系统解析回退**：DoH 失败时使用系统 DNS。该回退是明文的，会泄漏查询，UI 中标注为「系统回退（会泄漏）」

DoH 地址建议直接使用 IP，例如 `https://1.1.1.1/dns-query`，避免引导阶段的 DNS 依赖。

## 注入层 fake-IP

启用透明接管后，`getaddrinfo` / `GetAddrInfoW` 对公共域名返回 `198.19.0.0/16` 内的稳定 fake-IP，不发起真实 DNS 查询。连接时 Hook 将 fake-IP 还原为域名，并把目标交给引擎。

`AF_INET6` 请求返回 `::ffff:198.19.x.y`，由 IPv6 回环入口接管。

## 本地 DNS + fake-IP

覆盖使用 `GetAddrInfoExW`、Go 解析器等绕过 `getaddrinfo` 的程序：

1. 启用「本地 DNS」和「fake-IP」
2. 把系统 DNS 指向 `127.0.0.1:5353`（或自定义端口）
3. 应用拿到引擎 fake-IP，连接被 Hook 捕获后由 `FakeIpPool` 还原域名

fake-IP 只在透明接管真正运行时返回。接管关闭或注入失败时，本地 DNS 自动返回真实解析结果，避免应用拿到无法连接的地址。

fake-IP 网段必须是 /8 到 /30 的 IPv4 CIDR。默认 `198.18.0.0/16`；`198.19.0.0/16` 保留给注入层，配置会拒绝这一段。

## 本地 DNS 与上游地址

系统 DNS 指向本地 fake-IP 服务后，**上游服务器与 DoH 端点的主机名必须填 IP**，SNI 单独填域名。否则引擎在引导阶段也会拿到 fake-IP。检测到这种情况会直接报错，不会连接错误地址。

## 泄漏边界

- 注入层 fake-IP 不向本地网络发送域名查询
- DoH 走代理时，本地 ISP 看不到查询内容
- 「系统回退」会使用明文系统 DNS
- 应用自带 DoH、硬编码 IP、明文 UDP DNS 或直接写死真实 IP 的流量，不在这三条路径的完整覆盖内
- 透明 UDP 不转发；发往 fake-IP 的 UDP / QUIC 会被拒绝
