# 📈 量化交易系统

一个结构化的 A 股量化交易系统，基于 **Python 标准库** 实现，无需任何第三方依赖。

支持 **MA均线策略回测** 与 **实时模拟盘 GUI**，自动处理 A 股 T+1 规则。

## ✨ 功能

| 功能 | 说明 |
|:---|:---|
| 📊 **历史回测** | MA 均线策略回测，输出收益率和交易明细 |
| 🖥️ **实时模拟盘** | 图形界面，多股实时监控 |
| 📈 **K线图表** | 历史K线走势可视化 |
| 💰 **独立资金管理** | 每只股票单独设置投入金额 |
| 🔄 **T+1 规则** | 自动处理当日买入不可卖 |
| 💾 **记忆功能** | 关闭程序后自动保存持仓，重开恢复 |
| 📦 **可打包 exe** | 一键打包成 Windows 可执行程序 |

## 🏗️ 项目结构

```
quant_project/
├── data/              # 数据层
│   └── fetcher.py     # 腾讯财经接口 (K线 + 实时行情)
├── strategy/          # 策略层
│   ├── base.py        # 策略基类 (模板方法模式)
│   └── ma_cross.py    # MA均线交叉策略
├── backtest/          # 回测层
│   ├── engine.py      # 回测引擎 (模拟交易 + T+1 + 持久化)
│   └── metrics.py     # 绩效评估 (收益率/回撤)
├── gui/               # 界面层
│   └── app.py         # tkinter 图形界面
├── config/            # 配置层
│   └── settings.py    # 全局配置
├── main.py            # 项目入口
├── launcher.py        # GUI 启动器
├── requirements.txt
└── README.md
```

**模块化设计**：每个层职责单一，添加新策略只需在 `strategy/` 新建文件继承基类。

## 🚀 快速开始

### 环境要求

- Python 3.10+（推荐 3.13）
- 无需安装任何第三方库

### 运行命令行回测

```bash
python main.py
```

### 运行实时模拟盘 GUI

```bash
python main.py --realtime
```

### 打包成 exe

```bash
python -m PyInstaller --onefile --windowed --name 量化交易系统 launcher.py
```

## 🎮 GUI 使用指南

1. 在顶部输入股票代码（如 `600519`）→ 点击 **添加**
2. 或从下拉框快速选择预设股票
3. 修改 **资金** 输入框可设置每只股票的投入金额
4. 点击 **交易中/已暂停** 切换自动交易开关

## 📐 策略说明

### MA 均线交叉策略

- **金叉（买入）**：收盘价从 MA5 下方穿到上方
- **死叉（卖出）**：收盘价从 MA5 上方穿到下方
- **特点**：经典趋势跟踪策略，在趋势行情中表现好，震荡市易频繁交易

### 扩展新策略

在 `strategy/` 下新建文件，继承 `Strategy` 基类：

```python
from .base import Strategy

class MyStrategy(Strategy):
    def __init__(self):
        self.name = "我的策略"

    def generate_signal(self, klines):
        # 实现你的买卖逻辑
        return "hold"  # 或 "buy" / "sell"
```

## 🔧 数据源

使用 **腾讯财经** 免费接口：
- 历史K线：`web.ifzq.gtimg.cn`
- 实时行情：`qt.gtimg.cn`

无需注册、无需 API Key、无访问限制。

## ⚠️ 免责声明

本项目为**学习用途**，仅做模拟盘交易，不涉及真实资金，不构成投资建议。股市有风险，入市需谨慎。

---

