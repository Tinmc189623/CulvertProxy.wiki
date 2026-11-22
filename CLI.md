# CLI

发行包的 `cli\culvert.exe` 可以无界面运行引擎或做诊断。

```text
culvert run [--config <路径>] [--listen <地址:端口>] [--proxy <URL>] [--direct]
culvert resolve <域名> [--config <路径>]
culvert check [目标主机:端口] [--config <路径>]
culvert mcp
culvert version
```

## run

启动本地 SOCKS5 / HTTP 混合入口，并持续打印状态与日志。

```powershell
.\culvert.exe run
.\culvert.exe run --listen 127.0.0.1:1080
.\culvert.exe run --proxy socks5://user:pass@198.51.100.10:1080
.\culvert.exe run --proxy http://user:pass@proxy.example.com:8080
.\culvert.exe run --direct
```

- `--proxy` 可重复，添加临时上游后仍使用已保存的策略
- `--direct` 忽略已配置服务器，全部直连，仅用于排错
- `--config` 指向另一份配置文件
- `--listen` 覆盖本地入口地址与端口

按 `Ctrl+C` 停止。CLI 会读取图形界面相同的引擎配置；如果配置里启用了透明接管，CLI 也会执行注入。

## resolve

使用配置中的 DoH / 系统解析设置查询 A 与 AAAA：

```powershell
.\culvert.exe resolve example.com
.\culvert.exe resolve example.com --config .\config.json
```

该命令不会经过上游代理建立 DoH 隧道，适合快速验证解析设置。

## check

测试所有启用的上游服务器，目标默认 `1.1.1.1:443`：

```powershell
.\culvert.exe check
.\culvert.exe check example.com:443
```

输出握手延迟与错误。任一上游失败时进程返回非零退出码。

## version

```powershell
.\culvert.exe version
```

输出 CulvertProxy 版本与 Nexsteaduser 版权信息。

## mcp

通过 stdio 启动 MCP 服务。先启动 CulvertProxy 界面进程，然后把 `cli\culvert.exe mcp` 配置为 MCP 客户端命令。

可用工具：`culvert_status`、`culvert_get_config`、`culvert_list_connections`、`culvert_list_endpoints`、`culvert_list_rules`、`culvert_list_policies`、`culvert_start`、`culvert_stop`、`culvert_reload`、`culvert_test_endpoint`、`culvert_kill_connection`。

MCP 只通过当前用户隔离的命名管道连接界面，不监听网络端口；界面未运行时工具会报错。
