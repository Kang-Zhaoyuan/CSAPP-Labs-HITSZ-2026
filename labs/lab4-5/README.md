# Lab4–5：CUDA 矩阵乘法

`matrix_mul_lab4.cu` 为全局内存基线；`matrix_mul_lab5.cu` 实现共享内存分块，定义 `USE_CUBLAS` 时调用 `cublasSgemm`。

```bash
cd labs/lab4-5
bash compile.sh lab4 16 && ./a.out 1 1000    # ./a.out <check: 0|1> <N>
bash compile.sh lab5 16 && ./a.out 1 1000
bash compile.sh cublas 16 && ./a.out 1 1000
bash test.sh                                  # 边界尺寸校验
bash benchmark.sh                             # 评测输出至 build/measurements/
```

通过 `CUDA_ARCH=compute_XX` 指定目标架构（`compile.sh` 默认交由 `nvcc`，`benchmark.sh` 默认 `compute_35`）。

[评测结果](results/) · [Lab4 指导书](../../docs/实验4/) · [Lab5 指导书](../../docs/实验5/)
