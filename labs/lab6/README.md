# Lab6：Llama 推理优化

基于 [karpathy/llama2.c](https://github.com/karpathy/llama2.c)（[MIT](LICENSE)）。优化内核按 8 输出行使用 AVX2 + OpenMP，保持与标量一致的累加顺序，并通过 `-ffp-contract=off` 保证逐位一致。

```bash
cd labs/lab6
python3 download_models.py                                # 需校园网
make run runopt testmatmul
python3 benchmark.py --runs 5 --steps 256 --threads 8     # 输出至 build/benchmark_results.csv
```

尺寸追踪与性能采样（需 Linux `perf`、PMU 与 FlameGraph，通过 `FLAMEGRAPH_DIR` / `PERF_FREQ` 配置，输出至 `build/profile/`）：

```bash
make runtrace
./run-trace stories15M.bin -n 32 -t 0.0 -s 42
bash profile.sh stories110M.bin 256
```

[评测结果](results/) · [指导书](../../docs/实验6/)
