# 数据字典（gujian-data）

> 这份文档只描述当前公开 API 的字段与行为；行情字段会随数据源变化，不能把缺失字段当保证。

## 一、入口

```python
from gujian_data.config import Config
from gujian_data.datasource import DataHub
from gujian_data import tdx

hub = DataHub(Config())
```

`Config` 默认值在 `gujian_data/config.py`；可用 `config.json` 或环境变量覆盖。

## 二、DataHub

### `hub.quote(symbol)`

单只股票/指数实时快照。

| 字段（常见） | 含义 |
|---|---|
| `code` / `name` | 代码 / 名称 |
| `price` | 最新价 |
| `change_pct` | 涨跌幅（%） |
| `open` / `high` / `low` / `pre_close` | 开/高/低/昨收 |
| `volume` / `amount` | 成交量 / 成交额 |
| `source` | 本次实际命中的数据源 |

不保证所有数据源都返回全部字段；调用方应做空值处理。

### `hub.quotes(symbols)`

批量快照，返回 `{symbol: quote}`。适合自选池/持仓池。

### `hub.kline(symbol, days=300)`

日 K 线列表，常见字段：

| 字段 | 含义 |
|---|---|
| `date` | 交易日期 |
| `open` / `high` / `low` / `close` | OHLC |
| `volume` / `amount` | 成交量 / 成交额 |

### `hub.quote_buy(symbol)` / `hub.quote_sell(symbol)`

按买入/卖出各自的源顺序取价；失败源进入冷却，避免反复撞同一故障源。

### `hub.resolve(text)`

把代码/名称解析为内部 `Symbol`。适合“贵州茅台”“600519”混用输入。

### `hub.stock_list(force=False)`

股票列表；带缓存，`force=True` 强制刷新。

### `hub.bundle(symbol, days=None)`

把行情、K 线、资金流等打包，适合一次取全用于分析。具体字段以返回值为准。

## 三、tdx（通达信本地日线）

前提：设置 `GUJIAN_TDX_HOME`，目录结构：

```text
<GUJIAN_TDX_HOME>/
├─ sh/lday/sh600519.day
├─ sz/lday/sz000001.day
└─ bj/lday/bj920xxx.day
```

### `tdx.available()` / `tdx.health()`

检查本地数据是否存在、是否最新；`health()` 返回完整性与最新日期信息。

### `tdx.read_stock("600519")`

不复权日线数组：

```python
{
  "date": np.ndarray,   # YYYYMMDD
  "open": np.ndarray,
  "high": np.ndarray,
  "low": np.ndarray,
  "close": np.ndarray,
  "amount": np.ndarray,
  "volume": np.ndarray,
}
```

### `tdx.index_series("sh000001")`

指数日线数组，字段同上。

### `tdx.universe(refresh=False)`

全市场股票清单（含市场、代码等），用于批量研究。

### `tdx.adjusted_close(raw, dates=None)`

按复权因子计算复权收盘；没有因子时退回启发式处理。**做长期回测时优先使用复权数据。**

### `.day` 格式

每条 32 字节：

```text
date, open, high, low, close, amount, volume, reserved
价格按 100（股票）或 1000（ETF）缩放
```

## 四、行为边界

- 公开接口可能限流/变更；`DataHub` 会切换源，但不保证永远可用；
- 实时行情有延迟，不能当交易所级行情；
- 本地 `.day` 的完整性由你的数据文件决定；
- 本项目只做数据基础设施，不提供买卖信号或收益承诺。

> 快速验证：`python -m unittest discover -s tests -p "test_*.py"`。
