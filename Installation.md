# 安装与首次运行

## 系统要求

- Windows 11 24H2（build 26100）或更高
- x64
- 接管高完整性进程时需要以管理员身份运行

## 获取发布包

到 [Releases](https://github.com/Tinmc189623/CulvertProxy/releases/latest) 下载：CulvertProxy-win-x64.zip、CulvertProxy-1.0.2-x64.msi 或 CulvertProxy-1.0.2-x64.msix，以及 CulvertProxy-1.0.2-SHA256SUMS.txt。

MSI 按用户安装到 `%LOCALAPPDATA%\Programs\Nexsteaduser\CulvertProxy`。MSIX 需要先把随包的 `Nexsteaduser-CulvertProxy-Signing.cer` 放入当前用户的受信任根存储；发行签名是自签名开发证书，不是公共 CA。

```powershell
Get-FileHash .\CulvertProxy-win-x64.zip -Algorithm SHA256
```

压缩包是自包含发布，不需要预装 .NET 或 Windows App SDK。解压后：

- `CulvertProxy.exe`：WinUI 3 图形界面
- `cli\culvert.exe`：无界面 CLI
- `docs\`：架构与抗审查部署文档

发行包使用自签名开发证书；MSI 会显示未知发布者，MSIX 需要先信任随包的 `.cer`。正式公共分发应换用 CA 代码签名证书后重签。

## 首次运行

1. 运行 `CulvertProxy.exe`，或在首次启动时按配置向导选择透明接管、上游与 DNS
2. 打开「代理服务器」，添加上游 SOCKS5 或 HTTP CONNECT
3. 在「路由规则」中把目标进程、域名或 IP 段指向策略
4. 回到仪表盘，启动代理

默认本地入口是 `127.0.0.1:1080`，同时接受 SOCKS5 与 HTTP CONNECT。可以手动把客户端指向这个地址，不需要开启透明接管。

## 系统代理与透明接管

- **PAC 系统代理**：只覆盖读取 WinINET / PAC 的应用，例如浏览器与部分桌面程序。设置页可开启；退出应用时恢复原设置。
- **透明接管**：注入当前用户的 x64 进程，覆盖使用 Winsock 的程序，包括游戏启动器、命令行工具与自带网络栈的应用。需要单独启用。

两者可以同时使用。客户端连接 `127.0.0.1` 时会走回环直连，不会再次被接管。

## 数据目录

默认位置：

```text
%LOCALAPPDATA%\Nexsteaduser\CulvertProxy\
├─ config.json
├─ hook.conf
├─ logs\
└─ system-proxy-backup.json
```

程序目录放一个 `portable.flag` 文件会启用便携模式，`config.json` 与日志改存到程序目录的 `data` 下。`hook.conf` 仍固定在 LocalAppData，供已注入进程读取。

## 端口占用

默认端口 `1080` 被占用时，本地入口会启动失败并在日志与仪表盘显示错误。修改「设置 → 本地入口 → 端口」后保存。

## 升级

退出 CulvertProxy，替换程序文件即可。同一大版本内配置保持兼容；跨大版本的迁移要求会在发布说明中注明。

## 卸载

1. 在设置中关闭「系统代理」与「透明接管」
2. 退出 CulvertProxy
3. 删除程序目录
4. 如需彻底清理，删除 `%LOCALAPPDATA%\Nexsteaduser\CulvertProxy`

删除 `hook.conf` 前请确认没有残留的注入进程仍在使用旧配置；正常退出会写入 `enabled=0`。
