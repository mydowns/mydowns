# 麦思佛 (ChatApp) 项目说明文档

> **项目版本**: 2.3.1 | **最后更新**: 2026-05-05

## 项目概述

麦思佛是一个专业级深度测评、数字藏品、传统命理研究与轻社交服务的综合平台，包含移动端应用（uni-app）、后台管理系统（Yii2）、智能合约（Solidity）以及八字精算引擎等多个模块。

---

## 技术架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        客户端层                                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐│
│  │   移动端 (H5)    │  │  微信小程序      │  │   App (Android) ││
│  │   uni-app + Vue2 │  │   uni-app        │  │    uni-app       ││
│  └─────────────────┘  └─────────────────┘  └─────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        服务层                                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐│
│  │   后台管理 API   │  │  八字精算引擎    │  │  AI 聊天服务     ││
│  │   Yii2 + PHP 8   │  │   FastAPI + Python│ │  DeepSeek API   ││
│  └─────────────────┘  └─────────────────┘  └─────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        区块链层                                  │
│  ┌─────────────────┐  ┌─────────────────┐                      │
│  │   NFT 交易市场   │  │  钱包系统        │                      │
│  │   Solidity + Hardhat│ │  Web3.php       │                      │
│  └─────────────────┘  └─────────────────┘                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        数据层                                    │
│  ┌─────────────────┐  ┌─────────────────┐                      │
│  │   MySQL 5.7      │  │  Geth 私有链     │                      │
│  └─────────────────┘  └─────────────────┘                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 目录结构

```
chatapp/
├── mobile/              # 移动端应用 (uni-app)
├── manage/              # 后台管理系统 (Yii2)
├── contracts/           # 智能合约 (Solidity)
├── blockchain/          # 区块链相关文件 (ABI)
├── bazi_engine/         # 八字精算引擎 (Python)
├── database/            # 数据库迁移脚本
├── deploy/              # 部署配置
├── docs/                # 项目文档
└── geth-data/           # Geth 节点数据
```

---

## 模块详细说明 

### 1. 移动端应用 (mobile)

**技术栈**: uni-app + Vue 2 + Vuex + SCSS

**描述**: 跨平台移动应用，支持 H5、微信小程序、Android APP

**主要功能**:
- 用户认证与个人中心
- 心理测评模块 (MBTI、九型人格、DISC、EQ等)
- 职业测评
- 八字命理查询
- NFT 交易市场
- 钱包系统
- AI 智能聊天

**目录结构**:
```
mobile/
├── pages/               # 页面目录
│   ├── assess/         # 测评模块
│   ├── mbti/           # MBTI 测试
│   ├── nft/            # NFT 交易
│   ├── wallet/         # 钱包管理
│   └── ...
├── components/         # 公共组件
├── utils/              # 工具函数
├── static/             # 静态资源
├── pages.json          # 页面配置
└── manifest.json       # 应用配置
```

**构建命令**:
```bash
# H5 开发
npm run dev:h5

# H5 生产构建
npm run build:h5

# 微信小程序
npm run dev:mp-weixin
npm run build:mp-weixin

# App 开发
npm run dev:app
npm run build:app
```

---

### 2. 后台管理系统 (manage)

**技术栈**: Yii2 + PHP 8 + MySQL + Workerman

**描述**: 完整的后台管理平台，包含 API 和管理界面

**主要功能**:
- 用户管理
- 钱包与订单管理
- NFT 发行与交易管理
- AI 会话管理
- 测评配置管理
- 系统配置

**目录结构**:
```
manage/
├── api/                # RESTful API 模块
│   └── modules/v1/
│       └── controllers/
├── backend/           # 管理后台
│   ├── controllers/
│   └── views/
├── common/            # 公共代码
│   ├── config/
│   ├── models/
│   ├── services/
│   └── blockchain/     # 区块链交互服务
├── console/           # 命令行工具
├── frontend/          # 前台页面
└── vendor/            # Composer 依赖
```

**核心依赖**:
- `yiisoft/yii2` ~2.0.45
- `workerman/workerman` ^4.1
- `workerman/gateway-worker` ^4.0
- `web3p/web3.php` ^0.3.2
- `simplito/elliptic-php` ^1.0

---

### 3. 智能合约 (contracts)

**技术栈**: Solidity + Hardhat + OpenZeppelin

**描述**: NFT 交易平台的以太坊智能合约，支持 ERC-721 和 ERC-1155 标准

**合约列表**:
| 合约名称 | 标准 | 说明 |
|---------|------|------|
| ChatNFT721.sol | ERC-721 | 不可分割 NFT |
| ChatNFT1155.sol | ERC-1155 | 可分割 NFT |
| NFTMarketplace721.sol | - | 721 市场合约 |
| NFTMarketplace1155.sol | - | 1155 市场合约 |

**部署网络**: Geth 私有链

**命令**:
```bash
# 编译合约
npm run compile

# 部署到本地
npm run deploy:local

# 部署到私有链
npm run deploy

# 打开控制台
npm run console
```

---

### 4. 八字精算引擎 (bazi_engine)

**技术栈**: Python 3.12+ + FastAPI + sxtwl + skyfield

**描述**: 高精度八字排盘引擎，基于 VSOP87D + ELP2000 天文理论

**核心特性**:
- 四柱准确率 100% (285/285 测试用例)
- 起运时间准确率 100%
- 支持 100+ 神煞
- 真太阳时修正
- 晚子时、夏令时处理
- 完整的 RESTful API

**目录结构**:
```
bazi_engine/
├── app/
│   ├── api/           # FastAPI 路由
│   ├── core/          # 核心计算引擎
│   │   ├── bazi_model.py      # 八字模型
│   │   ├── bazi_calculator.py # 计算器
│   │   ├── shensha.py         # 神煞计算
│   │   └── astronomy.py       # 天文计算
│   ├── models/        # Pydantic 模型
│   └── utils/         # 工具函数
├── assets/            # 测试数据
├── data/              # 节气数据
├── tests/             # 测试用例
└── requirements.txt
```

**API 端点**:
| 端点 | 方法 | 说明 |
|-----|------|------|
| /api/bazi | POST | 计算八字 |
| /api/validate | POST | 验证结果 |
| /api/health | GET | 健康检查 |

---

### 5. 数据库 (database)

**技术栈**: MySQL 5.7

**主要表结构**:
- `chat_user` - 用户表
- `chat_wallet` - 钱包表
- `chat_wallet_order` - 钱包订单
- `chat_nft_item` - NFT 物品
- `chat_nft_listing` - NFT 挂牌
- `chat_nft_holding` - NFT 持有
- `chat_nft_transfer` - NFT 转账记录
- `chat_ai_session` - AI 会话
- `chat_sign_user` - 签到记录

**迁移脚本**:
```
database/
└── migrations/
    ├── 20260419_add_wallet_address.sql
    ├── 20260419_add_edition_fields.sql
    ├── 20260424_erc1155_multi_holder_support.sql
    └── 20260425_create_nft_listing_table.sql
```

---

### 6. 部署配置 (deploy)

**技术栈**: Nginx

**配置文件**: `deploy/nginx/chat.85it.com.conf`

---

## 系统依赖

### 运行环境
| 软件 | 版本要求 |
|-----|---------|
| PHP | >= 8.0 |
| Node.js | >= 14 |
| Python | >= 3.12 |
| MySQL | 5.7+ |
| Redis | 最新版 |

### PHP 扩展
- pdo_mysql
- gd
- curl
- json
- openssl

### Go ETH 客户端
- Geth (Ethereum Go client)

---

## 环境变量配置

### 移动端 (.env)
```env
VUE_APP_API_BASE_URL=https://api.example.com
VUE_APP_UPLOAD_URL=https://upload.example.com
VUE_APP_IMG_URL=https://img.example.com
```

### 后台管理
```php
// common/config/main-local.php
return [
    'components' => [
        'db' => [
            'class' => 'yii\db\Connection',
            'dsn' => 'mysql:host=localhost;dbname=chat',
            'username' => 'root',
            'password' => '',
        ],
    ],
];
```

---

## API 接口文档

### 认证接口
| 接口 | 方法 | 说明 |
|-----|------|------|
| /api/v1/auth/login | POST | 用户登录 |
| /api/v1/auth/register | POST | 用户注册 |
| /api/v1/auth/logout | POST | 退出登录 |

### 钱包接口
| 接口 | 方法 | 说明 |
|-----|------|------|
| /api/v1/wallet/info | GET | 获取钱包信息 |
| /api/v1/wallet/recharge | POST | 充值 |
| /api/v1/wallet/withdraw | POST | 提现 |

### NFT 接口
| 接口 | 方法 | 说明 |
|-----|------|------|
| /api/v1/nft/list | GET | NFT 列表 |
| /api/v1/nft/detail | GET | NFT 详情 |
| /api/v1/nft/mint | POST | 铸造 NFT |
| /api/v1/nft/purchase | POST | 购买 NFT |

### AI 接口
| 接口 | 方法 | 说明 |
|-----|------|------|
| /api/v1/ai/chat | POST | AI 对话 |
| /api/v1/ai/session | GET | 会话列表 |

---

## 安全说明

1. **用户密码**: 使用 bcrypt 加密存储
2. **JWT Token**: 用于 API 认证
3. **区块链交易**: 使用钱包签名
4. **敏感操作**: 需要二次验证

---

## 开发者信息

- **项目名称**: 麦思佛 (ChatApp)
- **当前版本**: 2.3.1
- **应用版本**: 1.1.9 (versionCode: 117)
- **AppID**: `__UNI__E401F92`
- **应用包名**: jiou

---

## 快速开始

### 1. 环境准备
```bash
# PHP 环境 (>= 8.0)
# Node.js 环境 (>= 14)
# Python 环境 (>= 3.12)
# MySQL 环境 (>= 5.7)
```

### 2. 初始化数据库
```bash
mysql -u root -p < database.sql
```

### 3. 安装后端依赖
```bash
cd manage
composer install
```

### 4. 安装移动端依赖
```bash
cd mobile
npm install
```

### 5. 启动服务
```bash
# 后台 API
cd manage
php yii serve --port=8080

# 八字引擎
cd bazi_engine
uvicorn app.main:app --host 0.0.0.0 --port 5000

# 移动端开发
cd mobile
npm run dev:h5
```

---

## 许可证

本项目为私有项目，仅供内部使用。

---

## 联系方式

如有问题，请联系开发团队。微信号: useself

## 项目网址

https://chat.85it.com 
