# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个企业级的多交易所加密货币自动化交易系统，采用严格的分层架构设计，支持网格交易、刷量交易、套利监控、价格提醒等多种交易策略。系统已完整适配 Hyperliquid、Backpack、Lighter、Binance、OKX、EdgeX 等主流交易所。

## 核心架构模式

### 1. 分层架构设计

```
┌─────────────────────────────────────────┐
│              启动脚本层                   │
│    run_*.py (系统入口点)                 │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│              API 层                      │
│    FastAPI + WebSocket + GraphQL        │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│            业务服务层                     │
│  grid/ | volume_maker/ | arbitrage/     │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│            领域模型层                     │
│     entities/ | value_objects/          │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│            适配器层                       │
│   exchanges/ (交易所统一接口)            │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│           基础设施层                      │
│   DI容器 | 日志系统 | 配置管理 | 事件系统   │
└─────────────────────────────────────────┘
```

### 2. 适配器模式实现

交易所适配器是系统的核心设计模式，通过统一的 `ExchangeInterface` 接口实现多交易所的透明接入：

- **核心接口**: `core/adapters/exchanges/interface.py`
- **适配器工厂**: `core/adapters/exchanges/factory.py`
- **统一管理**: `core/adapters/exchanges/manager.py`

每个交易所适配器都包含：
- REST API 实现 (`*_rest.py`)
- WebSocket 实现 (`*_websocket.py`) 
- 统一接口适配器 (`*.py`)
- 基础功能类 (`*_base.py`)

### 3. 依赖注入系统

基于 Python-injector 的 DI 容器，位于 `core/di/`：

- **容器**: `container.py` - 全局 DI 容器管理
- **模块注册**: `modules.py` - 服务模块批量注册
- **作用域管理**: `scopes.py` - 生命周期控制
- **装饰器**: `decorators.py` - 注入装饰器

### 4. 事件驱动架构

事件系统实现松耦合的组件通信：
- **事件基类**: `core/services/events/event.py`
- **事件处理器**: `core/services/events/event_handler.py`

## 系统启动方式

### 网格交易系统

```bash
# 使用 mise 环境
mise run start-grid

# 或直接启动
python3 run_grid_trading.py config/grid/lighter-long-perp-btc.yaml

# DEBUG 模式
python3 run_grid_trading.py config/grid/lighter-long-perp-btc.yaml --debug

# 批量启动 (tmux)
./scripts/start_all_grids.sh
```

**核心组件**:
- 网格协调器: `core/services/grid/coordinator/grid_coordinator.py`
- 执行引擎: `core/services/grid/implementations/grid_engine_impl.py`
- 策略实现: `core/services/grid/implementations/grid_strategy_impl.py`
- 终端 UI: `core/services/grid/terminal_ui.py`

### 刷量交易系统

```bash
# 使用 mise 环境
mise run start-volume

# 或直接启动
# Backpack 挂单模式
python3 run_volume_maker.py config/volume_maker/backpack_btc_volume_maker.yaml

# Lighter 市价模式
python3 run_lighter_volume_maker.py config/volume_maker/lighter_volume_maker.yaml
```

**核心组件**:
- 挂单模式: `core/services/volume_maker/implementations/volume_maker_service_impl.py`
- 市价模式: `core/services/volume_maker/implementations/lighter_market_volume_maker_service.py`
- 终端 UI: `core/services/volume_maker/terminal_ui.py`

### 监控系统

```bash
# 使用 mise 环境
mise run start-arbitrage
mise run start-price-alert

# 或直接启动
# 套利监控
python3 run_arbitrage_monitor.py

# 价格提醒
python3 run_price_alert.py config/price_alert/binance_alert.yaml

# 网格波动率扫描器
python3 grid_volatility_scanner/run_scanner.py
```

## 配置系统结构

配置文件位于 `config/` 目录，采用 YAML 格式：

### 交易所配置 (`config/exchanges/`)
- `*_config.yaml` - 各交易所 API 密钥和连接配置
- 统一认证配置结构，支持多账户

### 网格交易配置 (`config/grid/`)
- 网格类型: `follow_long` | `long` | `martingale_long`
- 智能策略: 剥头皮、本金保护、止盈、价格锁定
- 风控参数: 杠杆、保证金模式、精度设置

### 其他配置
- `config/volume_maker/` - 刷量交易配置
- `config/arbitrage/` - 套利监控配置
- `config/price_alert/` - 价格提醒配置
- `config/symbol_conversion.yaml` - 交易对转换映射

## 关键开发命令

### 开发环境设置

```bash
# 使用 mise + uv 快速设置 Python 环境
source activate_env.sh

# 或使用 mise 任务
mise run setup

# 激活虚拟环境
mise run shell

# 配置 API 密钥 (复制模板并修改)
cp config/exchanges/hyperliquid_example.yaml config/exchanges/hyperliquid_config.yaml
```

### 测试命令

```bash
# 交易所适配器测试
python3 test/test_lighter_price_subscription.py
python3 test/test_hyperliquid_orderbook_simple.py

# 清算价格验证
python3 test/verify_liquidation_price.py

# 日志优化测试
python3 test/test_log_optimization.py
```

### 工具脚本

```bash
# 马丁网格计算器
python3 tools/martin_grid_calculator.py

# 账户查询
python3 tools/query_account_simple.py
python3 tools/query_account_with_apikey.py

# 账户索引转换
python3 tools/convert_account_index.py
```

### 运维脚本

```bash
# 健康检查
./scripts/check_ports.sh

# 日志优化
./scripts/apply_log_optimization.sh

# 系统发布
./scripts/release.sh
```

## 代码组织原则

### 服务层接口分离

每个业务服务都严格遵循接口-实现分离：
- `interfaces/` - 抽象接口定义
- `implementations/` - 具体实现类
- `models/` - 数据模型和配置类

### 模块化设计

- **网格交易**: `core/services/grid/`
  - `coordinator/` - 协调器模块
  - `implementations/` - 核心实现
  - `scalping/` - 剥头皮策略
  - `capital_protection/` - 本金保护
  - `reserve/` - 现货预留管理

- **交易所适配**: `core/adapters/exchanges/`
  - `adapters/` - 各交易所实现
  - `utils/` - 工具类和日志

### 配置驱动

所有业务逻辑通过配置文件驱动，避免硬编码：
- 网格参数通过 YAML 配置
- 交易所连接通过配置文件
- 策略开关通过配置控制

## 重要架构约束

### 禁止的架构违规

- ❌ **跨层调用**: API 层不能直接调用适配器层
- ❌ **硬编码依赖**: 服务层不能硬编码具体实现
- ❌ **循环依赖**: 严禁模块间循环依赖
- ❌ **直接实例化**: 使用 DI 容器，避免 new 操作符

### 推荐的设计模式

- ✅ **适配器模式**: 交易所接口统一化
- ✅ **策略模式**: 交易策略可插拔
- ✅ **观察者模式**: 事件驱动通信
- ✅ **工厂模式**: 适配器和组件创建
- ✅ **依赖注入**: 组件解耦和测试

## 日志和监控

### 日志系统

- **统一日志入口**: `core/logging/logger.py`
- **优化日志格式**: `core/adapters/exchanges/utils/setup_logging.py`
- **日志位置**: `logs/` 目录按模块分类

### 健康检查

每个适配器都实现 `health_check()` 方法，返回详细的系统状态信息。

## 扩展指南

### 添加新交易所

1. 在 `core/adapters/exchanges/adapters/` 创建适配器文件
2. 继承 `ExchangeInterface` 实现所有抽象方法
3. 在 `factory.py` 中注册新的适配器
4. 创建对应的配置文件模板

### 添加新交易策略

1. 在相应服务目录的 `implementations/` 创建策略实现
2. 在 `interfaces/` 定义策略接口
3. 在 `models/` 定义配置模型
4. 更新协调器以支持新策略

### 添加新监控功能

1. 在 `core/services/` 创建新的服务目录
2. 遵循接口-实现分离模式
3. 创建对应的启动脚本 `run_*.py`
4. 添加配置文件模板

## 测试策略

### 单元测试
- 每个实现类都应有对应的单元测试
- 使用 pytest 框架，支持异步测试

### 集成测试
- 交易所适配器集成测试
- 端到端交易流程测试

### 性能测试
- WebSocket 连接稳定性测试
- 高频订单处理性能测试

## 部署和运维

### 进程管理
- 使用 tmux 进行多进程管理
- 提供批量启动/停止脚本

### 监控告警
- 系统健康状态监控
- 交易异常自动告警
- 日志分析和错误追踪

### 安全考虑
- API 密钥加密存储
- 网络连接 TLS 加密
- 权限最小化原则

## 常见问题解决

### 连接问题
1. 检查网络连接和防火墙设置
2. 验证 API 密钥和权限配置
3. 查看适配器日志确认错误原因

### 订单问题
1. 检查账户余额和保证金
2. 验证交易对精度和数量限制
3. 确认杠杆和保证金模式设置

### 性能优化
1. 调整 WebSocket 心跳间隔
2. 优化订单批量操作
3. 使用连接池减少延迟

---

**注意事项**: 本系统涉及真实金融交易，请在充分测试后使用，并严格遵守风险控制原则。
