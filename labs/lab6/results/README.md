# Lab6 评测结果

| 模型 | 标量 tok/s | AVX2 + OpenMP tok/s | 加速比 |
|---|---:|---:|---:|
| stories15M | 82.74 | 529.16 | 6.396× |
| stories42M | 27.70 | 205.42 | 7.416× |
| stories110M | 10.49 | 76.98 | 7.337× |

2026-10-30，源码提交 `58a0ac66`；Intel Core i7-10700（8C16T），Ubuntu 20.04（Linux 5.8.0-43），GCC 9.4.0；`-O3 -mavx2 -fopenmp -ffp-contract=off`，8 线程，5 轮均值，256 步，`temperature=0`，`seed=42`。

| 模型 | 权重矩阵尺寸 |
|---|---|
| stories15M | 288×288、768×288、288×768、32000×288 |
| stories42M | 512×512、1376×512、512×1376、32000×512 |
| stories110M | 768×768、2048×768、768×2048、32000×768 |

`stories110M` 标量基线（99 Hz cycles 采样）：`matmul` 占比 97.95%。

[逐轮数据](benchmark_formal.csv) · [权重校验和](model_checksums.sha256) · [性能报告](perf_110M_report.txt) · [火焰图](flamegraph_110M.svg)
