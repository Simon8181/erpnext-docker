# LTL 物流报价系统需求文档
# LTL Logistics Quote System Requirements

**版本**: 1.0  
**日期**: 2026-04-03  
**状态**: 待开发

---

## 1. 概述

### 1.1 项目背景
- 用于管理 LTL (Less Than Truckload) 物流报价
- 从 Google Sheets 导入现有报价数据
- 提供报价列表查看和搜索功能

### 1.2 访问信息
- URL: http://187.124.88.82:8090
- 用户: Administrator
- 密码: admin123

---

## 2. 功能需求

### 2.1 报价列表
- [ ] 显示关键信息：EW ID, Ship From, Ship To, Dimensions, Weight, DAT Price
- [ ] 支持搜索和筛选
- [ ] 分页显示

### 2.2 数据字段
| 字段 | 类型 | 描述 |
|------|------|------|
| EW Quote ID | Data | 报价单号 |
| Ship From | Data | 发货地 ZIP |
| Ship To | Small Text | 收货地址 |
| Dimensions | Data | 尺寸 (L x W x H inch) |
| Weight (LBS) | Float | 重量 (磅) |
| DAT Price | Currency | DAT 价格 |

### 2.3 数据导入
- [ ] 从 Google Sheets 导入
- [ ] 自动同步更新

---

## 3. 页面设计

### 3.1 列表页显示列
1. EW Quote ID (悬停: Quote ID from spreadsheet)
2. Ship From (悬停: Origin ZIP code)  
3. Ship To (悬停: Destination address)
4. Dimensions (悬停: Length x Width x Height in inches)
5. Weight (LBS) (悬停: Total weight in pounds)
6. DAT Price (悬停: Door to Door price)

---

## 4. 技术栈

- ERPNext v15
- Docker + Docker Compose
- MariaDB 10.11
- Redis

---

## 5. 待办

- [ ] 自动同步 Google Sheets
- [ ] 批量导出功能
- [ ] 价格计算器
- [ ] 客户管理
- [ ] 报表统计
