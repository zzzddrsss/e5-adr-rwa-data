# e5-adr-rwa-data — E5（ADR+RWA）日更只读产物

E5（ADR+RWA，固定 11 标的截面反转 3 多 3 空、持有 5 个纽约收盘日）的**每日只读产物**。
本仓只放聚合后的研究产物与冻结基底清单，不含代码、基底 npz、原始行情或模型权重。

- `latest.json`：当日指针（`engine=E5` / `engine_version` / `as_of` / `market_date` /
  `data_cutoff` / `next_update_at` / `file` / `bytes` / `sha256` / `rule_hash` /
  `frozen_basis` / `base_manifest_sha256` / `progress`）
- `daily/<YYYYMMDD>.json`：当日 E5 产物（active 周期、3 多 3 空、入场价、已结算周期、
  前向 30 期进度、规则口径、最新完整 1H 参考价、数据提醒）
- `manifest.json`：历史日产物索引（含 sha256），永久保留；旧日期文件移入公开归档仓
  `zzzddrsss/json-data`（`e5-adr-rwa-data/daily/<YYYYMMDD>.json`）
- `frozen_base/latest.json` + `frozen_base/e5_frozen_basis_v1.json`：冻结基底指针与不可变清单
  （规则快照/rule_hash、固定池、基线日 2026-12-28、基底种子覆盖率）

## 更新与消费

- 日更：每日 UTC 01:00（北京时间 09:00，纽约已收盘）跑一次，24 小时每天更新，不按纽约工作日限制；
  stale 判定按 24h 日历日（`as_of` 距当前 UTC 日期 > 1 天即 stale）。
- 端上读取顺序：本机产物根 → `raw.githubusercontent.com` → `cdn.jsdelivr.net`
  → `gcore.jsdelivr.net` → 本地缓存回退（实现见 `webui/core/e5_rwa_client.py`）。
- 仅当 Git 产物与本地缓存都不可用时，端上才回退 LEGACY 全池现算，并在返回中标明 `data_mode=LEGACY`。
- 证据口径：**development_exposed / research_only / accepted=false**；
  不宣称统计显著、不自动下单、不构成投资建议。
