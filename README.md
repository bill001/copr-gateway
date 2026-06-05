---

<!-- BADGE 行 -->
<p align="center">
  <img src="https://img.shields.io/github/stars/bill001/copr-gateway?style=for-the-badge" alt="Stars" />
  <img src="https://img.shields.io/github/license/bill001/copr-gateway?style=for-the-badge" alt="License" />
  <img src="https://img.shields.io/badge/status-active-brightgreen?style=for-the-badge" alt="Status" />
</p>

<!-- Logo 区 -->
<p align="center">
  <h1 align="center">R1R2 COPR Gateway</h1>
  <p align="center"><strong>一个模型名自动匹配最优 LLM —— 在 Cursor / Claude Code 里填 <code>copr-auto</code>，省 80% 成本，零运维。</strong></p>
</p>

---

[切换到中文版](#chinese) | [Switch to English](#english)

---

<a id="chinese"></a>
## 中文版

### ✨ 一句话定位

**在 Cursor 里填一个模型名 `copr-auto`，AI 自动帮你选最便宜/最快/最强的大模型，同时帮你压缩 Prompt 省钱 —— 这就是 R1R2 COPR Gateway。**

### 🎬 3 秒 Demo（文字描述 GIF 内容）

1. 打开 Cursor Settings → Models → 添加 OpenAI-compatible API
2. Base URL 填 `https://api.r1r2.com/v1`
3. API Key 填你的 COPR Key
4. 模型名填 `copr-auto`
5. 开始对话：同样的代码生成任务，系统自动根据复杂度把简单问题路由到 DeepSeek，复杂问题路由到 Claude，你啥也不用想
6. 打开 Dashboard，看到当月省了 ¥47.3，Prompt 压缩率 62%

> GIF 录制建议：16 秒，1280×720，展示从填 API 到看省钱 Dashboard 的完整流程。

### 🚀 Quick Start（快速开始）

```bash
# 1. 注册账号，创建 API Key
#    打开 https://api.r1r2.com/portal，微信/邮箱注册，进入「API 密钥」创建 Key

# 2. 如果你要自部署（开源版），用 Docker 一键拉起
docker pull ghcr.io/bill001/copr-gateway:latest
docker run -d -p 4000:4000 \
  -e LITELLM_MASTER_KEY=sk-your-master-key \
  -e DATABASE_URL=postgresql://user:pass@host:5432/copr \
  ghcr.io/bill001/copr-gateway:latest

# 3. 在 Cursor 里配置
#    Settings → Models → OpenAI API
#    Base URL: https://api.r1r2.com/v1  (或你的自部署地址)
#    API Key:  sk-your-master-key
#    Model:    copr-auto

# 4. 搞定！开始用 🌟
```

### 🏗️ 核心功能亮点

| 功能 | 说明 | 收益 |
|------|------|------|
| **copr-auto 智能路由** | 一个模型名，自动匹配最优 LLM（DeepSeek / Kimi / Qwen / Claude / GPT） | 零认知负担，永远用最好的 |
| **效率引擎（Prompt 压缩）** | 自动压缩上下文，长对话 Token 减少 60%+ | 大幅降低 API 调用费用 |
| **多模型聚合网关** | 统一接入 20+ LLM，一套 API 全打通 | 告别 5 个后台切换 |
| **钱包 + 订阅系统** | 预充值 + 套餐订阅，按量扣费，实时余额 | 成本透明，再也不怕超支 |
| **API Key 管理** | 创建/吊销/限额 Key，团队成员各用各的 | 告别共享 Admin Key 的安全噩梦 |
| **用量 Dashboard** | 每个模型的花费、Token 用量、QPS 可视化 | 老板也能看懂的成本报告 |
| **模型偏好策略** | 管理员可为不同任务设置模型优先级 | 10 人团队调 1 次，全员受益 |

### 🆚 对比：copr-auto vs OpenRouter vs 直连官方

| 维度 | copr-auto | OpenRouter | 直连 DeepSeek 官方 |
|------|-----------------|------------|-------------------|
| **需知道的模型名数量** | 1 个 (`copr-auto`) | N 个（每个模型一个） | 1 个 |
| **自动适配任务难度** | ✅ 不同任务不同模型 | ❌ 需手动切换 | ❌ 一个模型跑所有 |
| **Prompt 自动压缩** | ✅ 内置，省 60%+ | ❌ | ❌ |
| **钱包管理** | ✅ 多 Key、团队预算 | 有，但单 Key 模式 | ✅ 官方有 |
| **API 价格（含路由溢价）** | 官方价 + 0%（零加价） | 官方价 + 3-8% | 官方价 |
| **国内直连速度** | ✅ 国内服务器 | ⚠️ 海外节点 | ✅ 国内 |
| **注册门槛** | 微信/邮箱直接注册 | 邮箱 / Google | 手机号 + 实名 |
| **开源** | ✅ 核心网关开源 | ❌ 闭源 | ❌ 闭源 |

### 💰 Pricing（定价卡片）

```
┌────────────────────────────────────────────────────┐
│  🎁 免费套餐                                        │
│  月赠送 5 万 Token                                  │
│  包含 copr-auto 路由 + 基础 Prompt 压缩             │
│  适合个人尝鲜                                       │
├────────────────────────────────────────────────────┤
│  💎 专业版 ¥29/月                                   │
│  月含 500 万 Token                                  │
│  copr-auto 路由 + 完整效率引擎                      │
│  5 个 API Key + 用量 Dashboard                      │
│  适合重度个人开发者                                 │
├────────────────────────────────────────────────────┤
│  🏢 团队版 ¥99/月                                   │
│  月含 2000 万 Token                                 │
│  全部功能 + 模型偏好策略                            │
│  20 个 API Key + 团队预算控制                       │
│  适合 5-10 人团队                                   │
├────────────────────────────────────────────────────┤
│  🏭 企业版 按需报价                                  │
│  无限制 Token                                       │
│  企业 SSO + 审计日志                                │
│  私有化部署可选                                     │
│  适合 20 人以上团队                                 │
└────────────────────────────────────────────────────┘
```

> 所有模型调用按官方价格计费，COPR 零加价（内部员工零加价）。你付的每一分钱都是给模型厂商的，我们靠套餐服务费赚钱。

### 🗺️ Roadmap

- [x] copr-auto 智能模型路由 v1
- [x] Prompt 效率引擎
- [x] 多模型聚合网关
- [x] 钱包 + 订阅 + Key 管理
- [x] 用量 Dashboard
- [x] Cursor MCP 插件
- [x] 合同协议电子签署
- [x] Affiliate 邀请激励系统
- [ ] OpenRouter 兼容 API 层（让现有 OpenRouter 用户无缝迁移）
- [ ] VS Code 插件（一键配置）
- [ ] Webhook 用量告警
- [ ] FinOps 成本分析报表
- [ ] Claude Code MCP 深度集成
- [ ] 本地小模型 fallback 策略
- [ ] Grafana 用量大屏

### 🤗 社区

- 🌐 [官网 / 注册入口](https://api.r1r2.com/portal)
- 💬 [GitHub Discussions](https://github.com/bill001/copr-gateway/discussions) —— 提问、反馈、分享使用技巧
- 🐛 [Issue Tracker](https://github.com/bill001/copr-gateway/issues) —— Bug 反馈、Feature Request
- 📧 商务合作：r1r2_2020@163.com

### 📄 License

MIT License — 自由使用、修改、分发。

---

<a id="english"></a>
## English

### ✨ One-liner

**Type `copr-auto` in Cursor as your model name. The gateway auto-picks the best LLM for each request — cheaper, faster, and zero config.**

### 🎬 3-Second Demo (GIF description)

1. Open Cursor → Settings → Models → Add OpenAI-compatible API
2. Base URL: `https://api.r1r2.com/v1` | API Key: your COPR key | Model: `copr-auto`
3. Start coding — simple queries go to DeepSeek, complex ones to Claude, automatically
4. Open Dashboard → saved ¥47.3 this month, 62% prompt compression

### 🚀 Quick Start

```bash
# 1. Sign up & create API Key
#    Visit https://api.r1r2.com/portal, sign up with email/GitHub, create a key

# 2. Self-host with Docker (open-source version)
docker pull ghcr.io/bill001/copr-gateway:latest
docker run -d -p 4000:4000 \
  -e LITELLM_MASTER_KEY=sk-your-master-key \
  -e DATABASE_URL=postgresql://user:pass@host:5432/copr \
  ghcr.io/bill001/copr-gateway:latest

# 3. Configure in Cursor
#    Base URL: https://api.r1r2.com/v1 (or your self-hosted endpoint)
#    API Key:  sk-your-master-key
#    Model:    copr-auto

# 4. Done 🌟
```

### 🏗️ Core Features

| Feature | Description | Benefit |
|---------|-------------|---------|
| **copr-auto Smart Routing** | One model name, auto-picks the best LLM | Zero mental overhead |
| **Efficiency Engine** | Auto-compresses prompts, 60%+ token reduction | Slash your API bills |
| **Multi-Model Gateway** | Unified API for 20+ LLMs | No more 5 dashboard tabs |
| **Wallet + Subscription** | Prepaid balance + plans, pay-as-you-go | Transparent, no surprise bills |
| **API Key Management** | Create/revoke/quota keys per team member | Security without the headache |
| **Usage Dashboard** | Spend, tokens, QPS per model visualized | Boss-friendly cost reports |
| **Model Preference Policy** | Admin sets model priorities per task type | Configure once, 10-person team benefits |

### 🆚 copr-auto vs OpenRouter vs Official API Direct

| Dimension | copr-auto | OpenRouter | DeepSeek Official |
|-----------|-----------------|------------|-------------------|
| **Models to remember** | 1 (`copr-auto`) | N (one per model) | 1 |
| **Auto task-adaptive routing** | ✅ | ❌ | ❌ |
| **Built-in prompt compression** | ✅ 60%+ savings | ❌ | ❌ |
| **Team key management** | ✅ Multi-key + budget | Partial | ✅ |
| **API price markup** | 0% (at cost) | 3-8% markup | 0% (at cost) |
| **China-friendly latency** | ✅ CN servers | ⚠️ Overseas | ✅ CN |
| **Open source** | ✅ Core gateway | ❌ | ❌ |

### 💰 Pricing

```
┌────────────────────────────────────────────────────┐
│  🎁 Free Tier                                       │
│  50K tokens/month                                   │
│  copr-auto routing + basic compression              │
├────────────────────────────────────────────────────┤
│  💎 Pro ¥29/month (~$4)                             │
│  5M tokens/month                                    │
│  Full efficiency engine, 5 API keys, dashboard      │
├────────────────────────────────────────────────────┤
│  🏢 Team ¥99/month (~$14)                           │
│  20M tokens/month                                   │
│  Model policies, 20 API keys, team budget control   │
├────────────────────────────────────────────────────┤
│  🏭 Enterprise — custom quote                        │
│  Unlimited tokens, SSO, audit, on-prem available    │
└────────────────────────────────────────────────────┘
```

> COPR adds zero markup on model API costs. You pay exactly what the LLM providers charge. We make money from subscription fees — not from hiding costs.

### 🗺️ Roadmap

- [x] copr-auto v1 smart routing
- [x] Prompt efficiency engine
- [x] Multi-model unified gateway
- [x] Wallet + subscription + key management
- [x] Usage dashboard
- [x] Cursor MCP plugin
- [x] Contract e-signing
- [x] Affiliate referral system
- [ ] OpenRouter-compatible API layer
- [ ] VS Code extension (one-click setup)
- [ ] Webhook cost alerts
- [ ] FinOps analytics reports
- [ ] Claude Code MCP deep integration
- [ ] Local model fallback strategies
- [ ] Grafana usage dashboard

### 🤗 Community

- 🌐 [Website / Sign Up](https://api.r1r2.com/portal)
- 💬 [GitHub Discussions](https://github.com/bill001/copr-gateway/discussions)
- 🐛 [Issue Tracker](https://github.com/bill001/copr-gateway/issues)
- 📧 Business: r1r2_2020@163.com

### 📄 License

MIT License — free to use, modify, and distribute.

---

<!-- SEO 关键词段 -->
<!--
  copr-auto, AI model router, LLM gateway, Cursor model configuration, 
  DeepSeek API, Kimi API, Qwen API, OpenAI-compatible gateway,
  prompt compression, token cost optimization, API cost reduction,
  LLM cost management, team API key management, model routing,
  Cursor copr-auto, Claude Code cost saving, R1R2, 人一人二,
  模型路由, AI网关, Prompt压缩, API成本优化, Cursor配置,
  大模型聚合, DeepSeek省钱, Claude Code省钱
-->
