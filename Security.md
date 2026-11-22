# 安全

完整策略见 [SECURITY.md](https://github.com/Tinmc189623/CulvertProxy/blob/main/SECURITY.md)。

## 报告漏洞

发送到 **admin@nexsteaduser.com**，不要公开提交可利用细节。

报告包含：版本、Windows build、受影响组件、攻击前提、复现步骤或 PoC、预期与实际行为。不要附带真实密码、`hook.conf` 令牌或未脱敏日志。

## 安全边界

CulvertProxy 在目标进程内注入 DLL，并读取该进程的连接目标。这是透明接管的必要代价。以下情况不在防护范围内：

- 已取得管理员或内核权限的本地攻击者
- 用户主动开放到局域网的弱密码入口
- 用户选择的恶意上游代理
- SmartScreen 对未签名二进制的提示
- 依赖项的已知漏洞；由 Dependabot 和依赖审查跟踪

## 默认安全设计

- 接管入口只监听回环，CPX1 使用固定时间令牌比较
- 本地入口允许局域网时必须设置用户名密码
- 代理决策默认失败关闭，不静默直连
- 上游密码使用 DPAPI 当前用户范围加密
- DoH 可走代理；TLS 可固定叶证书指纹
- 无遥测、无云端上报，日志只写本地

## 加固建议

1. 本地入口保持 `127.0.0.1`
2. 抗审查环境关闭「回退直连」
3. 上游启用 TLS，配置 SNI；必要时固定证书指纹
4. 只在需要时以管理员运行
5. 从官方 Release 下载并校验 SHA-256
6. 正式分发前完成代码签名
7. 不在公开 Issue 贴配置、日志或令牌

## 供应链与质量门禁

- GitHub Actions 构建、测试并运行 CodeQL
- Dependabot 检查 NuGet 与 GitHub Actions 更新
- PR 执行 dependency-review，高危依赖直接失败
- `main` 禁止强制推送和删除，管理员同样受约束
- PR 合并要求 `windows` 与依赖审查检查通过，分支必须保持最新

## 支持的版本

1.x 接收安全更新。更早版本请先升级到最新 Release。
