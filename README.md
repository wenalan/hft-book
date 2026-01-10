
# mdBook 写作模板：HFT 系统关键组件（不含一步步实现教程）

这是一个 mdBook 骨架工程，用来写一本“讲关键组件的设计考量与优化方法”的 HFT 系统书。

## 快速开始
```bash
mdbook serve -n 0.0.0.0 -p 3000
# 浏览器打开：http://localhost:3000
```

## 目录入口
- `src/overview.md`：前言/定位
- `src/SUMMARY.md`：目录（支持二层及更多层级）
- 其它章节文件都已放好“写作模板”（可直接填内容）

## 写作建议（统一章结构）
每章尽量保持同一套结构：
1) 目标与范围
2) 不变量/约束（Correctness)
3) 常见方案与权衡（Design Trade-offs）
4) 性能抓手（Latency/Tail-latency knobs）
5) 失败模式与保护（Failure modes）
6) 如何量测与验证（Measurement）
7) Checklist（落地自检清单）
