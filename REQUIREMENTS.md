# LTL 报价系统需求文档 / LTL Quote System Requirements

## 项目概述 / Project Overview

- 项目名称: ERPNext LTL报价模块 / LTL Quote Module
- 版本: v1.0
- 日期: 2026-04-03

---

## 1. 功能需求 / Functional Requirements

### 1.1 报价管理 / Quote Management

| 需求ID | 描述 | 优先级 |
|--------|------|--------|
| FR-001 | 从Google Sheets导入LTL报价数据 | High |
| FR-002 | 查看报价列表，显示关键信息 | High |
| FR-003 | 搜索和筛选报价 | Medium |
| FR-004 | 创建新报价 | Medium |
| FR-005 | 编辑报价信息 | Medium |
| FR-006 | 报价状态管理（草稿/已提交/已接受/已拒绝） | Low |

### 1.2 数据字段 / Data Fields

| 字段名 | 类型 | 描述 | 必填 |
|--------|------|------|------|
| EW Quote ID | Data | 报价单号 | Yes |
| Ship From | Data | 发货地ZIP | Yes |
| Ship To | Small Text | 收货地址 | Yes |
| Dimensions | Data | 尺寸（长x宽x高 inch） | No |
| Weight (LBS) | Float | 重量（磅） | No |
| DAT Price | Currency | DAT价格 | No |
| Load # | Data | 运单号 | No |
| Marker Box | Data | 标记箱号 | No |
| Consignee Info | Small Text | 收货人信息 | No |
| Delivery Type | Select | 配送类型 | No |
| Pallet Count | Int | 托盘数 | No |
| Class | Data | 等级 | No |
| Trucking Price | Currency | 卡车运输价格 | No |
| CTC Price | Currency | CTC报价 | No |
| Worker | Data | 经办人 | No |
| RapidDeals Price | Currency | RapidDeals价格 | No |

---

## 2. 列表页面需求 / List View Requirements

### 2.1 显示列 / Columns to Display

- **EW Quote ID** - 悬停提示: "Quote ID from spreadsheet"
- **Ship From** - 悬停提示: "Origin ZIP code"
- **Ship To** - 悬停提示: "Destination address"
- **Dimensions** - 悬停提示: "Length x Width x Height in inches"
- **Weight (LBS)** - 悬停提示: "Total weight in pounds"
- **DAT Price** - 悬停提示: "Door to Door price"

### 2.2 列表功能 / List Features

- 支持按EW Quote ID搜索
- 支持按Ship From ZIP筛选
- 支持按日期范围筛选
- 显示总记录数

---

## 3. 技术需求 / Technical Requirements

### 3.1 系统环境 / System Environment

- ERPNext v15
- Docker + Docker Compose
- MariaDB 10.11
- Redis

### 3.2 API需求 / API Requirements

- RESTful API 访问
- 支持字段过滤
- 支持分页

---

## 4. 待开发功能 / TODO

- [ ] 自动从Google Sheets同步数据
- [ ] 报价批量导出功能
- [ ] 价格计算器
- [ ] 客户管理集成
- [ ] 报表功能

---

## 5. 备注 / Notes

- 初始数据: 6,323 条报价记录
- 访问URL: http://187.124.88.82:8090
- 管理员: Administrator / admin123
