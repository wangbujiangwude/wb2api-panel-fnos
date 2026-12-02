# WorkBuddy2API 面板 · 飞牛 fnOS 原生 FPK

把 [yreidev/workbuddy2api-panel](https://github.com/yreidev/workbuddy2api-panel) v1.15.2 移植成飞牛 fnOS **原生 FPK**（非 Docker），供 [老汪的飞牛应用源](https://github.com/wangbujiangwude/fndepot-source) 收录。

## 安装包

| 文件 | 适用 |
| --- | --- |
| `wb2api-panel_1.15.2_arm.fpk` | 仅 ARM64（aarch64）飞牛 NAS，fnOS 1.1.8 及以上 |

- 官方 `linux-arm64` 单文件二进制原样内置，不依赖 Docker
- 应用监听 Unix Socket，由 Python 标准库 AF_UNIX 网关对接飞牛统一网关 `/app/wb2api-panel`
- 网关负责剥前缀、改写上游 CSP（允许桌面 iframe 嵌套）、重写前端资源路径
- 账号与配置落在 `/vol1/@appdata/wb2api-panel`，卸载 / 升级不丢

## 使用

- 面板：应用中心点开「WorkBuddy2API 面板」
- API：`http://NAS地址:7863/v1`；Claude Code 使用不带 `/v1` 的地址
- 首次 `api_key` 留空，建议到「密钥」页设置管理员密钥
- 同 appname 不会覆盖升级：需先卸载再安装，数据目录保留

## 目录说明

- `manifest`：FPK 内的清单文件（供应用源校验 appname / version / platform）
- `ICON.PNG`：应用图标，取自上游 README 的项目 Logo
- `LICENSE` / `NOTICE`：上游 AGPL-3.0-only 许可与第三方声明

## 问题反馈

打包、安装与飞牛适配问题请在本仓库开 Issue；上游功能问题请到
[yreidev/workbuddy2api-panel](https://github.com/yreidev/workbuddy2api-panel/issues) 反馈。
