# API Gateway Skill 安装与使用指南

> **适用平台：** OpenClaw AI Agent  
> **Skill 来源：** https://clawhub.ai/byungkyu/api-gateway  
> **更新日期：** 2026-04-06

---

## 📖 目录

1. [简介](#简介)
2. [功能特性](#功能特性)
3. [前置要求](#前置要求)
4. [安装步骤](#安装步骤)
5. [配置说明](#配置说明)
6. [使用示例](#使用示例)
7. [支持的服务](#支持的服务)
8. [安全注意事项](#安全注意事项)
9. [常见问题](#常见问题)
10. [故障排查](#故障排查)

---

## 简介

**API Gateway** 是一个为 OpenClaw AI Agent 设计的技能（Skill），通过 [Maton.ai](https://maton.ai) 提供统一的 API 网关服务，让 AI Agent 能够安全、便捷地访问和操作多种第三方服务。

### 核心优势

- ✅ **统一接口**：通过单一 API 网关访问多个服务
- ✅ **OAuth 管理**：自动处理 OAuth 认证流程
- ✅ **安全可控**：API Key 不直接暴露第三方服务凭证
- ✅ **即插即用**：无需编写代码，仅需配置环境变量

---

## 功能特性

### 1. 多服务支持

API Gateway 支持以下服务类别：

#### 📧 邮件服务
- Gmail
- Outlook

#### 📅 日程管理
- Google Calendar
- Calendly

#### 📝 文档协作
- Google Docs
- Google Sheets
- Google Slides
- Notion
- Airtable

#### 💬 团队协作
- Slack
- Jira

#### 📊 数据分析
- Google Analytics Admin
- Google Analytics Data
- Google Search Console

#### 🎥 视频平台
- YouTube

#### 📈 营销工具
- Google Ads
- HubSpot

#### ☁️ 云存储
- Google Drive

### 2. OAuth 自动化管理

- 自动发起 OAuth 授权流程
- 安全存储和管理访问令牌
- 支持令牌自动刷新
- 可随时撤销服务连接

### 3. 端点访问

提供两个核心端点：

- **Gateway API**：`https://gateway.maton.ai` - 调用第三方服务 API
- **Control API**：`https://ctrl.maton.ai` - 管理 OAuth 连接和授权

---

## 前置要求

### 必需条件

1. **OpenClaw AI Agent**
   - 已安装 OpenClaw（版本 ≥ 2.0）
   - 配置文件可正常加载

2. **Maton.ai 账号**
   - 注册地址：https://maton.ai
   - 获取 API Key：https://maton.ai/settings

3. **第三方服务账号**
   - 需要访问的服务（如 Gmail、Notion、Slack 等）
   - 具有相应服务的访问权限

### 推荐环境

- macOS / Linux / Windows
- Node.js ≥ 18.0（如需本地开发）
- 稳定的网络连接

---

## 安装步骤

### 方法一：通过 ClawHub 安装（推荐）

```bash
# 1. 进入 OpenClaw 配置目录
cd ~/.openclaw

# 2. 使用 clawhub CLI 安装 skill
clawhub install byungkyu/api-gateway

# 3. 验证安装
clawhub list
```

### 方法二：手动安装

```bash
# 1. 克隆 skill 仓库
cd ~/.openclaw/skills
git clone https://github.com/clawhub/api-gateway.git

# 2. 重启 OpenClaw
openclaw restart
```

### 方法三：通过 OpenClaw Agent 安装

直接在 OpenClaw 对话中请求：

```
请安装这个 skill：https://clawhub.ai/byungkyu/api-gateway
```

---

## 配置说明

### 1. 设置环境变量

**macOS / Linux：**

```bash
# 临时设置（当前终端会话）
export MATON_API_KEY="your-maton-api-key-here"

# 永久设置（添加到 shell 配置文件）
echo 'export MATON_API_KEY="your-maton-api-key-here"' >> ~/.zshrc
source ~/.zshrc
```

**Windows（PowerShell）：**

```powershell
# 临时设置
$env:MATON_API_KEY="your-maton-api-key-here"

# 永久设置（用户环境变量）
[Environment]::SetEnvironmentVariable("MATON_API_KEY", "your-maton-api-key-here", "User")
```

### 2. 在 OpenClaw 配置中设置

编辑 `~/.openclaw/config.yaml`：

```yaml
env:
  MATON_API_KEY: "your-maton-api-key-here"
```

### 3. 获取 Maton API Key

1. 访问 [Maton.ai](https://maton.ai)
2. 注册/登录账号
3. 进入 [Settings](https://maton.ai/settings)
4. 复制 API Key

---

## 使用示例

### 示例 1：读取 Gmail 邮件

**用户请求：**
```
帮我查看最近 5 封未读邮件
```

**Agent 执行流程：**
1. 识别需要使用 Gmail 服务
2. 检查 OAuth 连接状态
3. 如未授权，提供授权链接
4. 调用 `gateway.maton.ai/gmail/messages` 端点
5. 返回邮件列表

**预期响应：**
```
已为您找到 5 封未读邮件：

1. [GitHub] Your repository has a new star
   来自: notifications@github.com
   时间: 2026-04-06 08:30

2. [Slack] New message in #general
   来自: feedback@slack.com
   时间: 2026-04-06 08:15

...
```

### 示例 2：创建 Google Calendar 事件

**用户请求：**
```
明天下午 3 点安排一个团队会议，时长 1 小时
```

**Agent 执行流程：**
1. 解析时间和事件信息
2. 调用 `gateway.maton.ai/google-calendar/events` 端点
3. 创建日历事件
4. 返回事件链接

### 示例 3：查询 Notion 数据库

**用户请求：**
```
查询 Notion 项目数据库中状态为 "进行中" 的任务
```

**Agent 执行流程：**
1. 连接到 Notion 服务
2. 调用数据库查询 API
3. 过滤状态字段
4. 返回任务列表

### 示例 4：发送 Slack 消息

**用户请求：**
```
在 Slack #general 频道发送消息：今天下午 5 点有全员会议
```

**Agent 执行流程：**
1. 连接到 Slack 服务
2. 调用 `chat.postMessage` API
3. 返回消息发送确认

---

## 支持的服务

### 完整服务列表

| 服务名称 | 类别 | 主要功能 | OAuth 要求 |
|---------|------|---------|-----------|
| Gmail | 邮件 | 读取、发送邮件 | ✅ |
| Google Calendar | 日程 | 管理事件和日程 | ✅ |
| Google Docs | 文档 | 创建、编辑文档 | ✅ |
| Google Sheets | 表格 | 操作电子表格 | ✅ |
| Google Slides | 演示 | 管理演示文稿 | ✅ |
| Google Drive | 存储 | 文件上传、下载 | ✅ |
| Google Analytics Data | 分析 | 查询流量数据 | ✅ |
| Google Analytics Admin | 分析 | 管理账号设置 | ✅ |
| Google Search Console | SEO | 网站性能监控 | ✅ |
| Google Ads | 广告 | 管理广告活动 | ✅ |
| Notion | 协作 | 笔记、数据库 | ✅ |
| Slack | 通讯 | 发送消息、文件 | ✅ |
| Airtable | 数据库 | 操作表格数据 | ✅ |
| HubSpot | CRM | 客户关系管理 | ✅ |
| YouTube | 视频 | 上传、管理视频 | ✅ |
| Jira | 项目管理 | 任务跟踪 | ✅ |
| Calendly | 日程 | 会议预约 | ✅ |
| Outlook | 邮件 | 邮件管理 | ✅ |

---

## 安全注意事项

### ⚠️ 重要提示

1. **API Key 安全**
   - 🔒 永远不要在公开代码仓库中暴露 `MATON_API_KEY`
   - 🔒 不要在聊天、截图中分享 API Key
   - 🔒 定期轮换 API Key（建议每 90 天）

2. **OAuth 授权**
   - API Key 本身**不**直接访问第三方服务
   - 必须通过 OAuth 授权流程，用户明确同意后才能访问
   - 可随时在 [Maton Settings](https://maton.ai/settings) 撤销授权

3. **权限最小化**
   - 仅授权必要的服务
   - 定期审查已授权的服务列表
   - 及时撤销不再使用的服务

4. **Agent 自主权**
   - 谨慎授予 Agent 自动调用权限
   - 建议设置手动确认机制
   - 避免在共享环境中存储 API Key

### 安全最佳实践

```yaml
# ✅ 推荐：在 config.yaml 中配置
env:
  MATON_API_KEY: "${MATON_API_KEY}"  # 从环境变量读取

# ❌ 不推荐：直接硬编码
env:
  MATON_API_KEY: "sk-xxxxx"  # 安全风险！
```

### 撤销授权

如需撤销第三方服务授权：

1. 访问 https://maton.ai/settings
2. 找到 "Connected Services" 部分
3. 点击对应服务的 "Revoke" 按钮
4. 确认撤销

---

## 常见问题

### Q1: 如何获取 Maton API Key？

**A:** 
1. 访问 https://maton.ai
2. 注册账号并登录
3. 进入 Settings → API Keys
4. 点击 "Generate New Key"
5. 复制并妥善保存

### Q2: OAuth 授权失败怎么办？

**A:** 
检查以下事项：
- ✅ 网络连接正常
- ✅ 浏览器允许弹窗
- ✅ 第三方服务账号有效
- ✅ API Key 正确配置

如仍有问题，尝试：
```bash
# 重新发起授权
# 在 Agent 对话中请求：
请重新授权 [服务名称]
```

### Q3: 支持哪些地区/语言？

**A:** 
- 支持全球所有地区
- 服务端点位于美国
- 支持 UTF-8 编码的所有语言

### Q4: API 调用有频率限制吗？

**A:** 
- Maton 平台：根据套餐不同，有不同调用限制
- 第三方服务：遵循各服务的 API 限制
- 建议：避免短时间内大量调用

### Q5: 数据存储在哪里？

**A:** 
- OAuth Token：存储在 Maton.ai 服务器（加密）
- API Key：存储在您的本地 OpenClaw 配置中
- 服务数据：不经过 Maton 存储，直接调用第三方 API

### Q6: 如何查看 API 调用日志？

**A:** 
访问 https://maton.ai/dashboard 查看调用历史和统计信息。

---

## 故障排查

### 问题 1: `MATON_API_KEY not found`

**症状：**
```
Error: MATON_API_KEY environment variable is not set
```

**解决方案：**
```bash
# 检查环境变量
echo $MATON_API_KEY

# 如果为空，设置环境变量
export MATON_API_KEY="your-key-here"

# 或在 config.yaml 中配置
```

### 问题 2: OAuth 连接超时

**症状：**
```
Error: OAuth connection timeout
```

**解决方案：**
1. 检查网络连接
2. 确认浏览器未阻止弹窗
3. 尝试手动访问授权链接
4. 清除浏览器缓存后重试

### 问题 3: API 调用返回 401 Unauthorized

**症状：**
```
Error: 401 Unauthorized - Invalid API Key
```

**解决方案：**
1. 确认 API Key 正确无误
2. 检查 API Key 是否过期
3. 在 Maton.ai 重新生成 API Key
4. 更新配置并重启 OpenClaw

### 问题 4: 服务返回 "Permission Denied"

**症状：**
```
Error: Permission denied for [service-name]
```

**解决方案：**
1. 访问 https://maton.ai/settings
2. 检查该服务是否已授权
3. 如未授权，重新发起 OAuth 流程
4. 授权时确保选择了正确的权限范围

### 问题 5: Skill 加载失败

**症状：**
```
Error: Failed to load skill: api-gateway
```

**解决方案：**
```bash
# 检查 skill 是否正确安装
ls -la ~/.openclaw/skills/

# 重新安装
clawhub uninstall byungkyu/api-gateway
clawhub install byungkyu/api-gateway

# 重启 OpenClaw
openclaw restart
```

---

## 进阶用法

### 1. 批量操作

```javascript
// 示例：批量发送 Slack 消息
const channels = ['#general', '#random', '#announcements'];
const message = '系统维护通知：今晚 10 点-12 点';

for (const channel of channels) {
  await callMatonAPI('slack', 'chat.postMessage', {
    channel,
    text: message
  });
}
```

### 2. 条件触发

```yaml
# config.yaml 示例
skills:
  api-gateway:
    autoInvoke: false  # 禁用自动调用
    requireConfirmation: true  # 需要确认
```

### 3. 自定义端点

如需访问 Maton 未列出的服务：

1. 联系 Maton 支持团队
2. 提交服务请求
3. 等待官方支持

---

## 相关资源

- 📚 **Maton 官方文档**: https://maton.ai/docs
- 🔧 **OpenClaw 文档**: https://docs.openclaw.ai
- 💬 **ClawHub 社区**: https://clawhub.ai
- 🐛 **问题反馈**: https://github.com/clawhub/api-gateway/issues

---

## 更新日志

### v1.0.0 (2026-04-06)
- ✅ 初始版本发布
- ✅ 支持 18 种第三方服务
- ✅ OAuth 自动化管理
- ✅ 完整文档

---

## 贡献指南

欢迎贡献代码、报告问题或提出建议！

### 贡献方式

1. Fork 仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 许可证

本 Skill 采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

---

## 联系方式

- **Skill 作者**: byungkyu
- **ClawHub 主页**: https://clawhub.ai/byungkyu/api-gateway
- **问题反馈**: https://clawhub.ai/byungkyu/api-gateway/issues

---

**🎉 感谢使用 API Gateway Skill！如有任何问题，欢迎随时联系。**
