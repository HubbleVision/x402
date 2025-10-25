# AGENTS.md - 项目代理说明文档 (v2)

本文档基于对代码仓库的全面扫描分析编写，旨在为项目贡献者、维护者和使用者提供一个精确、深入的指南，详细说明 `x402` 项目的架构、核心 API、设计规范和使用方法。

## 1. 项目概述

`x402` 是一个旨在标准化和简化“付费访问”流程的开放协议和工具集。它创造性地利用了 HTTP `402 Payment Required` 状态码，定义了一套客户端与服务端之间的交互规范。其核心理念是：“**一行代码接受数字美元，无手续费，2秒结算，最低支付金额 $0.001**”。

当客户端请求一个受 `x402` 保护的资源但未提供有效支付凭证时，服务端会返回 `402` 状态码及一个“挑战”（Challenge），该挑战包含了完成支付所需的信息。客户端库（如 `x402-axios`）会自动解析挑战，通过一个**Facilitator（协调器）**服务来处理链上交互（如签名和余额检查），引导用户完成支付，然后使用获取到的凭证重新发起请求，最终成功访问资源。

这种设计将链上操作的复杂性（如 Gas、RPC节点）完全从客户端和资源服务端抽象出来，极大地降低了集成难度。

## 2. 核心技术亮点

- **开放标准**: `x402` 是一个开放的、不依赖于任何单一第三方的协议。
- **HTTP 原生**: 无缝集成现有 HTTP 流程，无需额外的网络请求。
- **链与通证无关**: 设计上支持多链（已实现 EVM 和 SVM）和多通证。
- **信任最小化**: 支付流程采用 EIP-3009 等标准，确保协调器和资源服务器无法滥用用户资金。
- **极简集成**: 服务端一行中间件、客户端一个函数即可完成集成。

## 3. 关键流程图

`x402` 协议的核心交互流程涉及客户端、受保护的服务器和协调器服务。

```mermaid
sequenceDiagram
    participant Client as 客户端 (e.g., x402-axios)
    participant Server as 受保护的服务器 (e.g., Express + x402-express)
    participant Facilitator as 协调器服务 (e.g., https://x402.org)

    Client->>Server: GET /protected-resource (无凭证)
    activate Server
    Note over Server: 发现请求缺少 X-PAYMENT 头
    Server-->>Client: 402 Payment Required (响应体含支付要求)
    deactivate Server

    activate Client
    Note over Client: 解析 402 响应, 准备支付
    Client->>Facilitator: 准备链上交易 (获取签名等)
    activate Facilitator
    Facilitator-->>Client: 返回已签名的支付凭证
    deactivate Facilitator
    deactivate Client

    Client->>Server: GET /protected-resource (携带 X-PAYMENT 头)
    activate Server
    Note over Server: 收到凭证, 需验证
    Server->>Facilitator: POST /verify (验证凭证)
    activate Facilitator
    Facilitator-->>Server: { "isValid": true }
    deactivate Facilitator
    
    Note over Server: 验证通过, 处理业务逻辑...
    Server-->>Client: 200 OK (返回资源, 响应头含 X-PAYMENT-RESPONSE)
    deactivate Server
    
    Note over Server: (异步) 请求结算
    Server->>Facilitator: POST /settle (结算交易)
    activate Facilitator
    Note over Facilitator: 提交交易到区块链
    Facilitator-->>Server: { "success": true, "txHash": "0x..." }
    deactivate Facilitator
```

## 4. 项目结构详解

本项目采用 Monorepo 结构，将不同语言和模块的代码集中管理。

```
/
├───.github/                # CI/CD 自动化工作流 (测试, 格式化, 发布)
├───e2e/                    # 端到端(E2E)测试目录
│   ├───clients/            # E2E 测试客户端 (axios, fetch, httpx, requests)
│   ├───servers/            # E2E 测试服务端 (express, fastapi, flask, hono, next)
│   └───test.ts             # E2E 测试的主入口和运行器
├───examples/               # 不同语言和场景的示例代码
├───go/                     # Go 语言实现
│   └───pkg/gin/middleware.go # Gin 框架的中间件实现
├───java/                   # Java 语言实现
├───python/                 # Python 语言实现
│   └───x402/src/x402/      # Python 源码
│       ├───fastapi/middleware.py # FastAPI 中间件
│       └───flask/middleware.py   # Flask 中间件
├───specs/                  # 协议规范文档
│   └───x402-specification.md # x402 核心协议规范
├───static/                 # 静态资源 (流程图等)
└───typescript/             # TypeScript 语言实现 (Monorepo)
    ├───packages/           # TS 功能包
    │   ├───x402/           # 核心 x402 协议实现
    │   ├───x402-axios/     # Axios 客户端适配器
    │   ├───x402-express/   # Express 服务端适配器
    │   └───...             # 其他框架适配器 (fetch, hono, next)
    └───site/               # 项目文档站点
```

## 5. API 用法与代码示例

### 5.1 服务端集成 (一行代码添加付费墙)

只需在您的 HTTP 服务中添加一个中间件即可。

**TypeScript (Express)**
```typescript
// file: examples/typescript/servers/express/index.ts
import { paymentMiddleware } from '@coinbase/x402-express';

// ... Express App Setup ...

// 对所有路径收费 $0.01, 资金进入 0xYourAddress
app.use(paymentMiddleware('0xYourAddress', '$0.01'));

// 或者对特定路径收费
app.use(paymentMiddleware('0xYourAddress', { '/premium': '$0.05' }));
```

**Python (FastAPI)**
```python
# file: python/x402/src/x402/fastapi/middleware.py
from x402.fastapi import require_payment

# ... FastAPI App Setup ...

# 对 /premium 路径收费 $0.05
app.middleware("http")(require_payment(
    price="$0.05",
    pay_to_address="0xYourAddress",
    path="/premium"
))
```

**Go (Gin)**
```go
// file: go/pkg/gin/middleware.go
import "github.com/coinbase/x402/go/pkg/gin"

// ... Gin Engine Setup ...

// 对所有路径收费 0.01 USDC
amount, _ := new(big.Float).SetString("0.01")
router.Use(gin.PaymentMiddleware(amount, "0xYourAddress"))
```

### 5.2 客户端集成

客户端库会自动处理 `402` 响应、支付流程和重试。

**TypeScript (Axios)**
```typescript
import { applyX402 } from '@coinbase/x402-axios';
import axios from 'axios';

// 使用你的客户端私钥和协调器配置来增强 axios 实例
const client = applyX402(axios.create(), {
  privateKey: process.env.CLIENT_EVM_PRIVATE_KEY,
  facilitator: 'https://x402.org', // 默认协调器
});

// 像往常一样发起请求
const response = await client.get('http://localhost:3000/weather');
console.log(response.data); // { "temp": "75F", "conditions": "Sunny" }
```

## 6. 如何启动与测试

### 6.1 环境准备

- **Node.js** (v20.x+), **pnpm** (v9.x+)
- **Go**, **Python**, **Java/Maven** (用于对应语言的开发)
- 在项目根目录创建 `.env` 文件，并填入必要的私钥和地址：
  ```env
  SERVER_EVM_ADDRESS=YOUR_SERVER_WALLET_ADDRESS
  SERVER_SVM_ADDRESS=YOUR_SERVER_SOLANA_ADDRESS
  CLIENT_EVM_PRIVATE_KEY=YOUR_CLIENT_WALLET_PRIVATE_KEY
  CLIENT_SVM_PRIVATE_KEY=YOUR_CLIENT_SOLANA_PRIVATE_KEY
  ```

### 6.2 安装依赖

在项目根目录运行，`pnpm` 会自动安装所有 TypeScript 工作区的依赖。
```bash
pnpm install
```

### 6.3 运行端到端 (E2E) 测试

E2E 测试是验证项目的最佳方式。测试脚本会自动发现所有语言的客户端和服务端，并进行组合测试。

```bash
# 运行所有测试
pnpm test

# 在开发模式下运行 (仅测试 base-sepolia 和 solana-devnet)
pnpm test --dev

# 只测试 Python 和 Go 的实现
pnpm test -py -go

# 只测试特定的客户端和服务端组合
pnpm test --client=axios --server=express

# 只测试 EVM 相关的协议
pnpm test -f evm
```

### 6.4 运行单元测试

```bash
# 运行所有 TypeScript 包的单元测试
pnpm -r test
```

### 6.5 代码风格与格式化

```bash
# 检查格式
pnpm format:check

# 自动格式化
pnpm format

# Linter 检查
pnpm lint
```