# Lab3：循环展开、AVX 与 OpenMP

AVX 微内核为 2×32，外层采用 64×64 缓存分块；OpenMP 路径通过 Packing/Padding 支持非对齐尺寸。

```bash
cmake -S labs/lab3 -B labs/lab3/build -DCMAKE_BUILD_TYPE=Release
cmake --build labs/lab3/build --parallel
ctest --test-dir labs/lab3/build --output-on-failure --no-tests=error
cd labs/lab3/build
./dist/bins/lab3_gemm_unroll_sweep 256 256 256
python3 ../tools/plot_unroll.py
```

[指导书](../../docs/实验3/)
