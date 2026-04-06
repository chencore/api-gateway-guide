# API Gateway Skill - 安装与使用指南

> **适用平台：** OpenClaw AI Agent  
> **Skill 来源：** https://clawhub.ai/byungkyu/api-gateway  
> **更新日期：** 2026-04-06

---

## 简介

**API Gateway** 是一个为 OpenClaw AI Agent 设计的技能（Skill），通过 [Maton.ai](https://maton.ai) 提供统一的 API 网关服务，让 AI Agent 能够安全、便捷地访问和操作多种第三方服务。

### 核心优势

- ✅ **统一接口**：通过单一 API 网关访问多个服务
- ✅ **OAuth 管理**：自动处理 OAuth 认证流程
- ✅ **安全可控**：API Key 不直接暴露第三方服务凭证
- ✅ **即插即用**：无需编写代码，仅需配置环境变量

---

## 快速开始

### 1. 安装

```bash
# 方法一：通过 ClawHub 安装（推荐）
clawhub install byungkyu/api-gateway

# 方法二：手动安装
cd ~/.openclaw/skills
git clone https://github.com/clawhub/api-gateway.git
```

### 2. 配置

```bash
# 设置环境变量
export MATON_API_KEY="your-maton-api-key-here"
```

### 3. 使用

在 OpenClaw 对话中直接说：

```
"查最近 5 封未读邮件"
"在 Notion 查进行中的任务"
"在 Slack #general 发消息：下午 5 点开会"
```

---

## 支持的服务

API Gateway 支持以下 18 种服务：

| 服务名称 | 类别 | 主要功能 |
|---------|------|---------|
| Gmail | 邮件 | 读取、发送邮件 |
| Google Calendar | 日程 | 管理事件和日程 |
| Google Docs | 文档 | 创建、编辑文档 |
| Google Sheets | 表格 | 操作电子表格 |
| Notion | 协作 | 笔记、数据库 |
| Slack | 通讯 | 发送消息、文件 |
| Airtable | 数据库 | 操作表格数据 |
| YouTube | 视频 | 上传、管理视频 |
| ... | | |

[查看完整列表](#支持的服务)

---

## 安全注意事项

⚠️ **重要：**
- 🔒 永远不要在公开代码仓库中暴露 `MATON_API_KEY`
- 🔒 API Key 本身不直接访问第三方服务，需要 OAuth 授权
- 🔒 可随时在 [Maton Settings](https://maton.ai/settings) 撤销授权

---

## 文档

- 📖 [完整安装与使用指南](./docs/API-Gateway-Installation-Guide.md)
- 📚 [Maton 官方文档](https://maton.ai/docs)
- 🔧 [OpenClaw 文档](https://docs.openclaw.ai)

---

## 资源

- 🏠 **Skill 主页**: https://clawhub.ai/byungkyu/api-gateway
- 💬 **ClawHub 社区**: https://clawhub.ai
- 🐛 **问题反馈**: https://github.com/chencore/api-gateway-guide/issues

---

## 许可证

本 Skill 采用 MIT 许可证。

---

**🎉 感谢使用 API Gateway Skill！**
