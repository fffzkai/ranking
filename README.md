## 结构

- `event/<region>/event_<event_id>.json`：活动结榜快照，只含 `rank` 与 `score`。
  World Bloom 的每个章节是独立文件（章节 id 即榜线事件 id）。
- `forecast/local/<region>/<event_id>.json`：本地榜线预测（`forecast_ts` 为预测时间），
  每 10 分钟刷新一次。
  活动结榜 24 小时后，该活动的预测文件会被移出仓库。

```json
{
  "event_id": 220,
  "time": "2026-05-29 21:38:38",
  "rankings": [{"rank": 1, "score": 827260000}]
}
```
