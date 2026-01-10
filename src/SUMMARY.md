
# Summary

- [概述](overview.md)

- [全景与指标](metrics/index.md)
  - [Tick-to-trade 与延迟预算](metrics/t2t_budget.md)
  - [吞吐、延迟与尾延迟](metrics/tail_latency.md)

- [Market Data](md/index.md)
  - [接收链路的关键考量](md/pipeline_considerations.md)
  - [时间戳与时间对齐](md/timestamps.md)
  - [乱序、丢包与数据质量](md/disorder_loss.md)

- [Order Book](ob/index.md)
  - [Book 的正确性不变量](ob/invariants.md)
  - [数据结构与内存布局](ob/layout_ds.md)
  - [更新、校验与自愈](ob/validate_repair.md)

- [SPSC 与并发](ipc/index.md)
  - [SPSC Ring 的核心设计点](ipc/spsc_design.md)
  - [内存序、缓存行与伪共享](ipc/memory_cache.md)
  - [背压、溢出与降级策略](ipc/backpressure.md)

- [量测与定位](bench/index.md)
  - [延迟指标与采样方法](bench/metrics_sampling.md)
  - [差分基准与实验设计](bench/diff_benchmark.md)
  - [定位思路：从现象到根因](bench/profiling_playbook.md)
