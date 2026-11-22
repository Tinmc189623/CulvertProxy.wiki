# 开发与构建

## 环境

- Windows 11 24H2（build 26100）或更高，x64
- .NET 11 SDK
- PowerShell 7
- Visual Studio 2022，勾选「使用 C++ 的桌面开发」与 Windows SDK 10.0.26100

## 构建

```powershell
pwsh -NoProfile -File .\build.ps1
```

完整流程：原生 `CulvertHook.dll` → .NET 解决方案 → 全部测试。

端到端注入冒烟：

```powershell
pwsh -NoProfile -File .\build.ps1 -Smoke
```

发布自包含包：

```powershell
pwsh -NoProfile -File .\build.ps1 -Publish
```

产物：

- `artifacts\publish\win-x64\`：WinUI 应用与 `cli\culvert.exe`
- `artifacts\CulvertProxy-win-x64.zip`

发布时会补齐 WinUI 编译后的 `.xbf` 与 `.pri`，并移除符号文件。

## MSI 与 MSIX

```powershell
dotnet tool install --global wix --version 5.0.2
pwsh -NoProfile -File .\build.ps1 -Publish
pwsh -NoProfile -File .\installer\build-packages.ps1 -CertThumbprint <证书指纹>
```

安装包脚本使用 Windows SDK 的 makeappx.exe 与 signtool.exe，生成签名 MSI、MSIX、便携 ZIP 和 SHA-256 校验文件。

## 测试

```powershell
dotnet test .\tests\Nexsteaduser.CulvertProxy.Tests\Nexsteaduser.CulvertProxy.Tests.csproj -c Release
```

冒烟工具会真实注入探针，应在受控环境运行：

```powershell
.\tools\CulvertProxy.SmokeTest\bin\x64\Release\net11.0-windows10.0.26100.0\win-x64\CulvertProxy.SmokeTest.exe `
  .\tools\DotnetProbe\bin\x64\Release\net11.0-windows10.0.26100.0\win-x64\DotnetProbe.exe `
  --release-test
```

## 项目结构

```text
src/Nexsteaduser.CulvertProxy.App      WinUI 3 界面
src/Nexsteaduser.CulvertProxy.Core     引擎、协议、路由、DNS、注入
src/Nexsteaduser.CulvertProxy.Cli      CLI
native/src/CulvertHook.c               Winsock Hook
native/tools/probe.c                   原生诊断探针
tests/                                 单元与集成测试
tools/CulvertProxy.SmokeTest           端到端注入冒烟
docs/                                  架构与抗审查文档
```

## 贡献流程

1. 从 `main` 创建 `feat/`、`fix/`、`perf/`、`docs/` 或 `chore/` 分支
2. 修改并运行构建与测试
3. 涉及 Hook / 注入时运行冒烟
4. 提交 PR，填写模板中的验证与风险
5. 等待 `windows` 与依赖审查检查通过；`main` 禁止强制推送与删除
6. 使用 squash 合并，自动删除分支

完整要求见 [CONTRIBUTING.md](https://github.com/Tinmc189623/CulvertProxy/blob/main/CONTRIBUTING.md)。

## 文档入口

- [README](https://github.com/Tinmc189623/CulvertProxy/blob/main/README.md)
- [架构](https://github.com/Tinmc189623/CulvertProxy/blob/main/docs/ARCHITECTURE.md)
- [抗审查部署](https://github.com/Tinmc189623/CulvertProxy/blob/main/docs/ANTI-CENSORSHIP.md)
- [在线主页](https://tinmc189623.github.io/CulvertProxy/)
