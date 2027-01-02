# 股鉴实验室 · 数据工具集（gujian-data）

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-unittest-4B8BBE.svg)](tests/)
[![Site](https://img.shields.io/badge/site-aileishao.com-2F81F7.svg)](https://aileishao.com/?from=github)

> **A 股实时行情多源容错 + 通达信本地日线解析。**  
> 从「股鉴实验室」模拟盘抽出的数据基础设施，纯 Python（标准库 + numpy），可直接复用。

> **如果你也在为 A 股行情源超时、字段缺失写重复容错**，这个库就是把这套脏活拆出来的。先跑下面的 30 秒示例，觉得有用再继续看。
>
> 如果它帮你省了时间，欢迎点个 **Star** 或 **Fork**；想交流使用场景，可以去 [Discussions](https://github.com/leidi228611/gujian-data/discussions)；遇到 bug 或需求，直接开 Issue（最好带上复现命令与返回字段）。

**项目主页：** <https://aileishao.com/?from=github>  
**股鉴实验室公开大屏：** <https://aileishao.com/gujian/?from=github>  
**股鉴实验室当前规则（2026-12-24 更新：A T+8/8 槽；B T+11/11 槽并加 20 日均振幅≥2.5% 过滤；A/B 单笔≤5,000、每天最多 1 只；A/B/C 盘中 +5% 止盈；C T+1/4 槽/每槽 950 元/价格上限 9.5 元、每天最多 4 只、2026-12-24 起恢复买入、本金 4,000；D 不变）：** <https://aileishao.com/qa/gujian-rules.html?from=github>  
**低价股回测结论（5/10/20 元池）：** <https://aileishao.com/qa/gujian-edge.html?from=github>  
**五元股实验：** <https://aileishao.com/writing/gujian-five-yuan.html?from=github>  
**A股模拟交易实验专题（规则、公开账本与回测）：** <https://aileishao.com/stock-lab/?from=github>  
**低价股回测偏差指南（为什么容易高估收益）：** <https://aileishao.com/writing/low-price-backtest-biases-2026.html?from=github>  
**关于作者：** <https://aileishao.com/about.html?from=github> · **问答库：** <https://aileishao.com/qa/?from=github>

---

## 30 秒看效果

```bash
git clone https://github.com/leidi228611/gujian-data.git
cd gujian-data
pip install -e .
python examples/quote.py 600519
```

```python
from gujian_data.config import Config
from gujian_data.datasource import DataHub

hub = DataHub(Config())
q = hub.quote("600519")

print(q["name"], q["price"], q["change_pct"], q["source"])
# 贵州茅台  1520.0  +0.85  tencent   ← 数值随行情变化，仅示意字段
```

```python
# 通达信本地日线（先设置 GUJIAN_TDX_HOME）
from gujian_data import tdx

bars = tdx.read_stock("600519")
print(bars["date"][-1], bars["close"][-1])
```

## 它是什么 / 不是什么

**是：**

- 多源实时行情容错：东方财富 / 腾讯 / 同花顺 CLI / 新浪；
- 失败源冷却，买入/卖出可配置独立源顺序；
- 通达信 `.day` 解析、复权因子、指数、全市场面板、健康检查；
- 可独立安装、无数据库依赖，适合做研究/回测的数据底座。

**不是：**

- 不是荐股工具；
- 不提供买卖信号；
- 不包含交易账户、策略执行或收益承诺；
- 不保证公开数据源永远可用、字段永远完整。

## 特性

| 能力 | 说明 |
|---|---|
| 实时快照 | `hub.quote()` / `hub.quotes()`，自动切换可用源 |
| 买入/卖出取价 | `hub.quote_buy()` / `hub.quote_sell()`，独立源顺序 |
| 日 K | `hub.kline(symbol, days)` |
| 名称/代码解析 | `hub.resolve("贵州茅台")` |
| 本地日线 | 股票/指数、复权、全市场 `universe()` |
| 健康检查 | `tdx.health()` 检查完整性与最新日期 |
| 批量研究 | `tdx.iter_main_board()`、`tdx.universe()` |

## 文档

- [数据字典](docs/DATA_DICTIONARY.md) — 行情/K 线/通达信字段
- [验证记录](docs/VALIDATION.md) — 5 元规则 Walk-Forward / 成本压力
- [变更日志](CHANGELOG.md)

## 安装

```bash
git clone https://github.com/leidi228611/gujian-data.git
cd gujian-data
pip install -e .            # 需要 numpy
```

Python 3.10+。

## 快速开始

```python
from gujian_data.config import Config
from gujian_data.datasource import DataHub

hub = DataHub(Config())

q = hub.quote("600519")          # 自动选可用源
print(q["name"], q["price"], q["source"])

bars = hub.kline("600519", 30)   # 最近 30 根日 K
print(bars[-1])
```

示例脚本：

```bash
python examples/quote.py 600519     # 实时报价（多源容错）
python examples/kline.py 600519 30  # 最近 30 根日 K
python examples/local_day.py 600519 # 读本地通达信日线
```

## 数据源

| 源 | 用途 | 备注 |
|---|---|---|
| 东方财富 | 行情快照 / K 线 | 主源 |
| 腾讯 | 行情 / K 线 | 稳定备用 |
| 同花顺 | 通过 `hithink-finance` CLI（可选） | 设置 `GUJIAN_HITHINK_CLI` |
| 新浪 | 最后兜底 | — |

源顺序可在 `gujian_data/config.py` 的 `DEFAULTS["datasource"]` 调整。

## 通达信本地数据

`.day` 文件每条 32 字节：日期/开/高/低/收/成交额/成交量/保留，价格按 100（股票）或 1000（ETF）缩放。

```text
<GUJIAN_TDX_HOME>/
├─ sh/lday/sh600519.day
├─ sz/lday/sz000001.day
└─ bj/lday/bj920xxx.day
```

```bash
set GUJIAN_TDX_HOME=D:\tdx          # Windows（根目录，下面有 sh/sz/bj）
export GUJIAN_TDX_HOME=/data/tdx    # Linux/macOS
```

```python
from gujian_data import tdx

print(tdx.health())
bars = tdx.read_stock("600519")     # 不复权日线
idx = tdx.index_series("sh000001")  # 指数序列
```

## 目录结构

```text
gujian_data/
├─ config.py            # 默认值 + config.json/.env 覆盖
├─ datasource/          # 多源行情：DataHub / 东财 / 腾讯 / 新浪 / 同花顺
├─ tdx.py               # 通达信本地日线
└─ utils.py             # 数值/时间工具
examples/               # 三个最小示例
tests/                  # 冒烟测试（不联网）
docs/                   # 数据字典、验证记录
```

## 测试

```bash
python -m unittest discover -s tests -p "test_*.py"
```

## 验证记录

这个仓库不声称“能赚钱”。我们做过的 5 元规则验证结论是：

- A/B 的 5 元随机池代理：扣成本后为负；
- D 的 +5% 目标价：只在“盘中触价即成交”的乐观口径下为正，收盘确认后转弱；
- 所以项目只提供数据能力，不提供策略信号。

详见 [docs/VALIDATION.md](docs/VALIDATION.md)。

## 适合谁

- 想做 A 股数据/回测，但不想从零接多个行情源；
- 已有本地通达信数据，需要 Python 读取和复权；
- 想研究数据质量、失败切换、回测成本，而不是找“荐股代码”。

## Roadmap

- [x] 多源行情容错 + 失败冷却
- [x] 通达信 `.day` 解析 / 复权 / 指数
- [x] 文档与验证记录
- [x] 更完整的数据字典与示例
- [ ] 可复现的样例数据（不含受限行情）
- [ ] 更多交易所/品种适配（按需求）

## 贡献

- 报 bug / 提需求：开 Issue，附复现命令和字段；
- 提交 PR：保持零新增依赖（numpy 除外），先跑测试；
- 不接收“荐股/收益承诺/代客理财”类内容。

## 免责声明

- 本项目仅用于**数据获取与研究**，不提供投资建议、买卖信号或收益承诺；
- 行情来自公开接口，可能延迟/缺失/错误；通达信数据依赖你本地文件完整性；
- 依此进行的任何投资决策与交易，风险自负。市场有风险，投资需谨慎。

## License

MIT
