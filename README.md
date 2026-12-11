<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

# Yunoc —— 企业级跨境安全连接

[![官方网站](https://img.shields.io/badge/Website-www.yunoc.com-2B53C4)](https://www.yunoc.com/)
[![免费试用](https://img.shields.io/badge/Free%20Trial-新用户注册即享-2E7D32)](https://www.yunoc.com/#trial)
[![断线保护](https://img.shields.io/badge/Kill%20Switch-系统级防本地IP回落-0F766E)](docs/kill-switch.md)
[![MCP 服务](https://img.shields.io/badge/MCP%20Server-com.yunoc%2Fsite-1F7A8C)](https://github.com/shunshun9876/yunoc-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Yunoc](https://www.yunoc.com/) 是一款面向跨境办公、海外开发与 AI 工具高频使用者的**企业级安全连接服务**，采用成熟行业加密标准传输，提供 **Windows、macOS、Android 官方客户端**以及全平台接入指南。

本仓库是 Yunoc 的公开产品手册与安全特性文档，重点介绍**系统级断线保护（Kill Switch）**、**保护隐私不泄露真实本地 IP**以及**稳定使用各类海外 AI 服务与开发工具**的实操指南。

---

## 核心特性

### 1. 系统级断线保护（Kill Switch）：防本地 IP 意外回落
普通网络连接在 Wi-Fi 波动、切换蜂窝网络、笔记本休眠唤醒或切换线路的瞬间，应用程序往往会自动回落到本地常规网络直连，导致真实本地公网 IP 暴露。

- **Windows / macOS 官方客户端内置系统防火墙级断线保护**：当安全连接意外断开时，直接由操作系统网络防护层阻断非加密通道的公网出站请求，直至连接重新建立或由你主动解除保护；默认支持放行局域网设备（如打印机、NAS），并可选更收紧的严格模式。
- **Android 官方客户端对接系统连接保护**：支持在客户端「设置 → 系统连接保护」中开启 Android 系统级始终开启与阻断未加密连接保护。
- 深入工作原理与操作边界详见：[断线保护（Kill Switch）专题说明](docs/kill-switch.md)。

### 2. 护航海外 AI 服务与跨境开发，降低风控中断风险
对于 **ChatGPT、Claude、Gemini、Cursor** 等对登录地区与出口 IP 一致性敏感的海外 AI 平台与开发服务：

- 配合**固定目标地区线路（如美国、台湾等）+ 全局模式 + 断线保护**，有效避免网络抖动时请求瞬间回落到本地 IP，大幅减少会话中断、反复验证与异常风控提示。
- 支持桌面端应用密码锁与虚拟网络接口地址自动避让，减少多工具并存环境下的连接冲突。
- 实操配置与选型建议详见：[AI 服务与跨境工作流稳定接入指南](docs/ai-workflow.md)。

### 3. 透明的隐私边界与凭据隔离
- **不出售个人数据，不进行跨应用广告追踪**：客户端运行数据仅用于建立与维护用户选择的连接服务；断线保护开关、应用密码锁与连接偏好仅保存在本机。
- **双套凭据隔离**：网站账号密码与第三方客户端使用的连接凭据相互独立；使用 Yunoc 官方客户端可直接以网站账号一键登录并自动同步线路，无需手工抄写配置。
- 完整数据说明与用户权利见官方[隐私政策](https://www.yunoc.com/privacy)与[服务条款](https://www.yunoc.com/terms)。

### 4. 多端灵活覆盖与高性价比套餐
- **新用户免费试用**：注册账号即自动赠送免费试用时长，无需绑卡，先实测体验再按需选购（[立即体验](https://www.yunoc.com/#trial)）。
- **付费套餐不限同时在线设备数**：覆盖月付常规套餐与 365 天有效期流量包，满足手机、电脑与多台办公设备同时在线（[查看套餐与价格](https://www.yunoc.com/plans)）。

---

## 全平台支持一览

| 平台 | 接入方式 | 断线保护 / 隐私防护 | 官方文档 |
| --- | --- | --- | --- |
| **Windows** | Yunoc 官方客户端（一键登录同步） | 内置系统防火墙级断线保护（含严格模式、局域网放行）、应用密码锁 | [Windows 指南](https://www.yunoc.com/guide/windows) |
| **macOS** | Yunoc 官方客户端（Apple 芯片，一键登录同步） | 内置系统防火墙级断线保护（含严格模式、局域网放行）、应用密码锁 | [macOS 指南](https://www.yunoc.com/guide/macos) |
| **Android** | Yunoc 官方客户端（一键登录同步） | 客户端直达 Android 系统级始终开启与阻断未加密连接保护 | [Android 指南](https://www.yunoc.com/guide/android) |
| **iPhone / iPad** | 主流安全连接客户端（订阅导入 / 账号密码配置） | 按官方指南配置，不改变本机其他系统设置 | [iOS 指南](https://www.yunoc.com/guide/ios) |
| **Linux / OpenWrt** | 命令行客户端 / 路由器 LuCI 配置 | 适用于服务器、开发机与家庭局域网统一接入 | [Linux 指南](https://www.yunoc.com/guide/linux) · [OpenWrt 指南](https://www.yunoc.com/guide/openwrt) |

> 查看各平台最低系统要求与安装包入口：[客户端下载与兼容性说明](https://www.yunoc.com/download#compatibility)

---

## 专题文档与排障入口

- **[断线保护（Kill Switch）深度说明](docs/kill-switch.md)**（[English](docs/kill-switch.en.md)）
- **[海外 AI 服务与跨境远程办公指南](docs/ai-workflow.md)**（[English](docs/ai-workflow.en.md)）
- **官网全套文档**：
  - [套餐对比与选型](https://www.yunoc.com/plans) · [流量额度规则](https://www.yunoc.com/plans/data) · [同时在线设备规则](https://www.yunoc.com/plans/devices)
  - [连接模式对比（全局 / 分流 / 回国）](https://www.yunoc.com/guide/modes) · [海外访问国内站点指南](https://www.yunoc.com/guide/return-china) · [跨境远程办公指南](https://www.yunoc.com/guide/cross-border-remote)
  - [帮助中心（按症状排查）](https://www.yunoc.com/help) · [Windows 虚拟网卡排查](https://www.yunoc.com/help/windows-virtual-adapter) · [常见问题 FAQ](https://www.yunoc.com/faq)

---

## 面向 AI 智能体与开发者

Yunoc 提供公开只读远程 MCP 服务（`com.yunoc/site`，端点 `https://www.yunoc.com/mcp`），支持 Claude Code、Cursor、VS Code 等客户端免鉴权实时查询在售套餐与全部 30 个官网公开页的 Markdown 正文：

- 专项接入仓库：[shunshun9876/yunoc-mcp](https://github.com/shunshun9876/yunoc-mcp)
- Official MCP Registry：https://registry.modelcontextprotocol.io/v0.1/servers/com.yunoc%2Fsite/versions/latest
- Glama MCP Connector：https://glama.ai/mcp/connectors/com.yunoc/site

---

## 支持与许可

- 日常使用与技术问题请登录后通过官网会员中心提交工单；隐私与数据请求请联系 `privacy@yunoc.com`。
- 本仓库仅包含公开产品说明与使用文档，基于 [MIT License](LICENSE) 发布。
