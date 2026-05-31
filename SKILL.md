---
name: mcdonalds-mcp
description: "麦当劳中国 MCP (Model Context Protocol) 技能，支持优惠券查询与领取、门店查询、菜单浏览、订单创建、积分兑换等完整点餐流程。"
description_en: "McDonald's China MCP (Model Context Protocol) skill for coupon management, store search, menu browsing, order creation, and points redemption."
homepage: https://github.com/TimCheung-jx/mcdonalds-mcp
metadata:
  {
    "openclaw":
      {
        "emoji": "🍟",
        "requires": { "bins": ["mcporter"] },
      },
  }
---

# 麦当劳 MCP 技能 / McDonald's MCP Skill

通过 mcporter 连接麦当劳中国官方 MCP 服务，实现 AI 驱动的智能点餐体验。

Connect to McDonald's China official MCP service via mcporter for AI-powered ordering experience.

## 功能特性 / Features

| 功能 / Feature | 说明 / Description |
|----------------|-------------------|
| 🎫 优惠券管理 / Coupon Management | 查询、领取、管理优惠券 / Query, claim, and manage coupons |
| 📍 门店查询 / Store Search | 查找附近门店、支持到店/外送/得来速 / Find nearby stores, support pickup/delivery/DT |
| 🍔 菜单浏览 / Menu Browsing | 查看餐品、营养信息 / Browse menu items and nutrition info |
| 📦 订单管理 / Order Management | 创建订单、查询状态 / Create orders and check status |
| 💰 价格计算 / Price Calculation | 自动匹配最优优惠券 / Auto-match best coupons |
| 🎁 积分兑换 / Points Redemption | 积分换券、换商品 / Redeem points for coupons or products |
| 📅 活动日历 / Campaign Calendar | 查看当月营销活动 / View monthly campaigns |

## 前置要求 / Prerequisites

1. **mcporter** - MCP 客户端工具 / MCP client tool
2. **麦当劳 MCP Token** - 从 https://open.mcd.cn/mcp 申请 / Apply at https://open.mcd.cn/mcp

## 快速开始 / Quick Start

### 1. 安装 mcporter / Install mcporter

```bash
npm install -g mcporter
```

### 2. 配置 MCP Token / Configure MCP Token

编辑你的 mcporter 配置文件：
Edit your mcporter config file:

```bash
# 配置文件位置 / Config file location:
# ~/.openclaw/workspace/config/mcporter.json (OpenClaw)
# ~/.mcporter/mcporter.json (Global)
```

添加麦当劳 MCP 配置：
Add McDonald's MCP configuration:

```json
{
  "mcpServers": {
    "mcdonalds": {
      "type": "streamablehttp",
      "url": "https://mcp.mcd.cn",
      "headers": {
        "Authorization": "Bearer…P_TOKEN_HERE"
      }
    }
  }
}
```

⚠️ **安全提示 / Security Notice**: 不要将包含真实 Token 的配置文件提交到 Git！
Never commit config files with real tokens to Git!

### 3. 验证连接 / Verify Connection

```bash
mcporter list mcdonalds --schema
```

## 使用示例 / Usage Examples

### 查询可用优惠券 / Query Available Coupons

```bash
mcporter call mcdonalds.available-coupons
```

### 自动领取所有优惠券 / Auto-claim All Coupons

```bash
mcporter call mcdonalds.auto-bind-coupons
```

### 查询我的优惠券 / Query My Coupons

```bash
mcporter call mcdonalds.query-my-coupons page=1 pageSize=20
```

### 查询附近门店（到店自取）/ Query Nearby Stores (Pickup)

```bash
mcporter call mcdonalds.query-nearby-stores beType=1 searchType=2 city="上海市" keyword="陆家嘴"
```

### 查询配送地址 / Query Delivery Addresses

```bash
mcporter call mcdonalds.delivery-query-addresses
```

### 查询活动日历 / Query Campaign Calendar

```bash
mcporter call mcdonalds.campaign-calendar
```

### 查询积分账户 / Query Points Account

```bash
mcporter call mcdonalds.query-my-account
```

## 完整工具列表 / Complete Tool List

| 工具名 / Tool Name | 功能 / Function |
|-------------------|----------------|
| `available-coupons` | 查询可领取优惠券 / Query claimable coupons |
| `auto-bind-coupons` | 自动领取所有优惠券 / Auto-claim all coupons |
| `query-my-coupons` | 查询我的优惠券 / Query my coupons |
| `query-store-coupons` | 查询门店可用优惠券 / Query store coupons |
| `query-nearby-stores` | 查询附近门店 / Query nearby stores |
| `delivery-query-addresses` | 查询配送地址 / Query delivery addresses |
| `delivery-create-address` | 创建配送地址 / Create delivery address |
| `delivery-query-stores` | 查询可配送门店 / Query deliverable stores |
| `query-meals` | 查询菜单 / Query menu |
| `query-meal-detail` | 查询餐品详情 / Query meal details |
| `list-nutrition-foods` | 营养信息列表 / Nutrition info list |
| `calculate-price` | 计算价格 / Calculate price |
| `create-order` | 创建订单 / Create order |
| `query-order` | 查询订单 / Query order |
| `campaign-calendar` | 活动日历 / Campaign calendar |
| `query-my-account` | 查询账户 / Query account |
| `mall-points-products` | 积分商品 / Points products |
| `mall-product-detail` | 商品详情 / Product details |
| `mall-create-order` | 创建积分订单 / Create points order |
| `mall-order-list` | 商城订单列表 / Mall order list |
| `query-meal-assistance` | 团餐助餐服务 / Group meal assistance |
| `now-time-info` | 当前时间 / Current time |

## 点餐流程 / Ordering Workflow

### 到店自取 / Pickup
1. `query-nearby-stores` - 查找门店 / Find store
2. `query-meals` - 浏览菜单 / Browse menu
3. `calculate-price` - 计算价格 / Calculate price
4. `create-order` - 创建订单 / Create order

### 麦乐送 / Delivery
1. `delivery-query-addresses` - 查询地址 / Query addresses
2. `delivery-query-stores` - 查询可配送门店 / Query deliverable stores
3. `query-meals` - 浏览菜单 / Browse menu
4. `calculate-price` - 计算价格 / Calculate price
5. `create-order` - 创建订单 / Create order

## 注意事项 / Notes

- **速率限制 / Rate Limit**: 600 次/分钟 / 600 requests/minute
- **服务区域 / Service Area**: 中国大陆（不含港澳台）/ Mainland China only
- **使用限制 / Usage Limit**: 仅限非商业用途 / Non-commercial use only
- **认证方式 / Auth**: Bearer Token

## 官方资源 / Official Resources

- **麦当劳 MCP 平台 / McDonald's MCP Platform**: https://open.mcd.cn/mcp
- **官方文档 / Official Docs**: https://open.mcd.cn/mcp/doc
- **GitHub 仓库 / GitHub Repo**: https://github.com/M-China/mcd-mcp-server

## 故障排除 / Troubleshooting

### 401 错误 / 401 Error
Token 无效或过期，请重新申请 / Token invalid or expired, please reapply.

### 429 错误 / 429 Error
触发速率限制，请降低请求频率 / Rate limit triggered, please reduce request frequency.

## 许可证 / License

MIT License - 详见 LICENSE 文件 / See LICENSE file for details.

---

**免责声明 / Disclaimer**: 本 Skill 为社区开源项目，非麦当劳官方出品。使用请遵守麦当劳 MCP 服务条款。
This Skill is a community open-source project, not officially affiliated with McDonald's. Use in compliance with McDonald's MCP terms of service.
