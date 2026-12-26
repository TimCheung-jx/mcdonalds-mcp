# 🍟 麦当劳 MCP 技能 / McDonald's MCP Skill

[![License: MIT + NO CLAUDE](https://img.shields.io/badge/License-MIT%20%2B%20NO%20CLAUDE-red.svg)](LICENSE)
[![OpenClaw Skill](https://img.shields.io/badge/OpenClaw-Skill-blue.svg)](https://openclaw.ai)
![MCP](https://img.shields.io/badge/Protocol-MCP-purple.svg)

> 通过 MCP (Model Context Protocol) 连接麦当劳中国官方服务，让 AI 帮你点麦当劳！
> Connect to McDonald's China official service via MCP, let AI order McDonald's for you!

[English Version](#english-version) | [中文版](#中文版)

---

## 中文版

### 📋 功能介绍

本 Skill 封装了麦当劳中国官方 MCP 服务，提供完整的智能点餐能力：

- 🎫 **优惠券管理** - 查询、领取、自动匹配最优优惠券
- 📍 **门店查询** - 到店自取、麦乐送、得来速(Drive Through)
- 🍔 **菜单浏览** - 完整菜单、营养信息、价格计算
- 📦 **订单管理** - 创建订单、查询状态、支付跟踪
- 🎁 **积分兑换** - 积分换券、换商品
- 📅 **活动日历** - 当月营销活动一览

### 🚀 快速开始

#### 1. 安装 mcporter

```bash
npm install -g mcporter
```

#### 2. 申请麦当劳 MCP Token

1. 访问 https://open.mcd.cn/mcp
2. 使用手机号登录
3. 进入控制台，点击【激活】申请 Token

#### 3. 配置 mcporter

编辑 `~/.openclaw/workspace/config/mcporter.json`：

```json
{
  "mcpServers": {
    "mcdonalds": {
      "type": "streamablehttp",
      "url": "https://mcp.mcd.cn",
      "headers": {
        "Authorization": "Bearer…P_YOUR_TOKEN_HERE"
      }
    }
  }
}
```

⚠️ **重要**: 不要将包含真实 Token 的配置提交到 Git！

#### 4. 验证安装

```bash
mcporter list mcdonalds --schema
```

### 💡 使用示例

```bash
# 查询可领取优惠券
mcporter call mcdonalds.available-coupons

# 一键领取所有优惠券
mcporter call mcdonalds.auto-bind-coupons

# 查询附近门店（到店自取）
mcporter call mcdonalds.query-nearby-stores beType=1 searchType=2 city="上海市" keyword="陆家嘴"

# 查询活动日历
mcporter call mcdonalds.campaign-calendar

# 查询积分余额
mcporter call mcdonalds.query-my-account
```

### 📁 项目结构

```
mcdonalds-mcp/
├── SKILL.md              # OpenClaw Skill 定义
├── README.md             # 本文件
├── config.example.json   # 配置示例（脱敏）
└── LICENSE               # MIT 许可证
```

### 🔧 完整工具列表

| 工具名 | 功能 |
|--------|------|
| `available-coupons` | 查询可领取优惠券 |
| `auto-bind-coupons` | 自动领取所有优惠券 |
| `query-my-coupons` | 查询我的优惠券 |
| `query-store-coupons` | 查询门店可用优惠券 |
| `query-nearby-stores` | 查询附近门店 |
| `delivery-query-addresses` | 查询配送地址 |
| `delivery-create-address` | 创建配送地址 |
| `delivery-query-stores` | 查询可配送门店 |
| `query-meals` | 查询菜单 |
| `query-meal-detail` | 查询餐品详情 |
| `list-nutrition-foods` | 营养信息列表 |
| `calculate-price` | 计算价格 |
| `create-order` | 创建订单 |
| `query-order` | 查询订单 |
| `campaign-calendar` | 活动日历 |
| `query-my-account` | 查询账户/积分 |
| `mall-points-products` | 积分商品 |
| `mall-product-detail` | 商品详情 |
| `mall-create-order` | 创建积分订单 |
| `mall-order-list` | 商城订单列表 |
| `query-meal-assistance` | 团餐助餐服务 |
| `now-time-info` | 当前时间 |

### ⚠️ 注意事项

- **速率限制**: 600 次/分钟
- **服务区域**: 中国大陆（不含港澳台）
- **使用限制**: 仅限非商业用途
- **认证方式**: Bearer Token

### 🔗 相关链接

- [麦当劳 MCP 平台](https://open.mcd.cn/mcp)
- [官方文档](https://open.mcd.cn/mcp/doc)
- [麦当劳 MCP GitHub](https://github.com/M-China/mcd-mcp-server)

---

## English Version

### 📋 Introduction

This Skill wraps McDonald's China official MCP service, providing complete AI-powered ordering capabilities:

- 🎫 **Coupon Management** - Query, claim, and auto-match best coupons
- 📍 **Store Search** - Pickup, McDelivery, and Drive Through
- 🍔 **Menu Browsing** - Full menu, nutrition info, price calculation
- 📦 **Order Management** - Create orders, check status, payment tracking
- 🎁 **Points Redemption** - Redeem points for coupons or products
- 📅 **Campaign Calendar** - Monthly marketing campaigns

### 🚀 Quick Start

#### 1. Install mcporter

```bash
npm install -g mcporter
```

#### 2. Apply for McDonald's MCP Token

1. Visit https://open.mcd.cn/mcp
2. Login with your phone number
3. Go to console and click 【Activate】to apply for Token

#### 3. Configure mcporter

Edit `~/.openclaw/workspace/config/mcporter.json`:

```json
{
  "mcpServers": {
    "mcdonalds": {
      "type": "streamablehttp",
      "url": "https://mcp.mcd.cn",
      "headers": {
        "Authorization": "Bearer…P_YOUR_TOKEN_HERE"
      }
    }
  }
}
```

⚠️ **Important**: Never commit config files with real tokens to Git!

#### 4. Verify Installation

```bash
mcporter list mcdonalds --schema
```

### 💡 Usage Examples

```bash
# Query available coupons
mcporter call mcdonalds.available-coupons

# Auto-claim all coupons
mcporter call mcdonalds.auto-bind-coupons

# Query nearby stores (pickup)
mcporter call mcdonalds.query-nearby-stores beType=1 searchType=2 city="Shanghai" keyword="Lujiazui"

# Query campaign calendar
mcporter call mcdonalds.campaign-calendar

# Query points balance
mcporter call mcdonalds.query-my-account
```

### 📁 Project Structure

```
mcdonalds-mcp/
├── SKILL.md              # OpenClaw Skill definition
├── README.md             # This file
├── config.example.json   # Config example (sanitized)
└── LICENSE               # MIT License
```

### 🔧 Complete Tool List

See Chinese version above for full list.

### ⚠️ Notes

- **Rate Limit**: 600 requests/minute
- **Service Area**: Mainland China only (excluding HK, MO, TW)
- **Usage Limit**: Non-commercial use only
- **Auth Method**: Bearer Token

### 🔗 Related Links

- [McDonald's MCP Platform](https://open.mcd.cn/mcp)
- [Official Docs](https://open.mcd.cn/mcp/doc)
- [McDonald's MCP GitHub](https://github.com/M-China/mcd-mcp-server)

---

## 📄 License

MIT License © 2026 TimCheung-jx

---

**Disclaimer**: This is a community open-source project, not officially affiliated with McDonald's. Please use in compliance with McDonald's MCP terms of service.

**免责声明**: 本 Skill 为社区开源项目，非麦当劳官方出品。使用请遵守麦当劳 MCP 服务条款。
