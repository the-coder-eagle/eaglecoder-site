---
title: "MiniGPT 源码复习与 CUDA C++ 练习"
description: "沿着我喜的前向计算，复习二维 CUDA 矩阵乘法与共享内存求和。"
publishedAt: 2026-12-04
tags: ["MiniGPT", "CUDA", "矩阵乘法", "共享内存"]
---

这次复习沿两份代码走。先在 `mini_llm_review.py` 里跟着“我喜”从字符编号走到下一字的分数。然后在 `cuda_lab` 里从内核启动、二维矩阵乘法，一直走到 32 个数的块内求和。每个例子都可以先选定一个位置，把它用到的输入、下标和结果手算一遍，再运行程序核对。

## MiniGPT 的输入与前向计算

### Corpus 与 get_batch

`Corpus` 负责把文字变成模型能使用的整数。它保存字符表 `chars` 和字典 `stoi`。字符表的第 `i` 项决定编号 `i` 代表哪个字符，`stoi` 则用字符反查编号。本文的 MiniGPT 每次读写一个字符，所以一个汉字、字母或空格都可以是一个 token，也就是模型处理文本的最小单位。固定词表一共 4,372 项，没收录的字符共用最后一个编号 `UNK`。

训练时，函数 `get_batch()` 从已经编码的长序列里抽取多个等长片段。**批次**是一组放在一起处理的样本，下面用 `B` 表示样本数。**窗口**是从原文连续取出的输入位置，长度记为 `T`。例如原文是“我喜欢学习”，从开头取长度为 3 的输入“我喜欢”，对应的标签是“喜欢学”。标签比输入向右错一格，因此输入中的“欢”要和它后面的“学”配对。

可以先把原文换成编号 `[0,1,2,3,4,5]`，手动指定两个起点 `0` 和 `2`。张量可以先理解为能记录形状、类型和所在设备的数组。这里最初的一维张量只存整数，`torch.stack()` 将长度相同的两行沿新加的批次维叠起来。

```python
import torch

source = torch.tensor([0, 1, 2, 3, 4, 5])
starts = [0, 2]
T = 3

x = torch.stack([source[i:i + T] for i in starts])
y = torch.stack([source[i + 1:i + T + 1] for i in starts])

print("x", x.tolist(), tuple(x.shape))
print("y", y.tolist(), tuple(y.shape))
assert x.tolist() == [[0, 1, 2], [2, 3, 4]]
assert y.tolist() == [[1, 2, 3], [3, 4, 5]]
```

在项目中的 Windows PowerShell 里，可以把这段保存为 `review_batch.py`，从项目根目录运行 `.\.venv\Scripts\python.exe review_batch.py`。`tolist()` 将张量换成普通 Python 列表，方便逐项看值。`shape` 记下各维度的长度。两张表的形状都是 `[2,3]`，第一维数样本，第二维数位置。

`[source[i:i + T] for i in starts]` 是 Python 列表推导式。读它时，先知道右边的 `for` 会逐个取起点，再看左边如何取片段。`i:i + T` 是切片，取起点但不取终点。源码用 `torch.randint(len(source) - block_size, (batch_size,))` 抽起点，其中 `(batch_size,)` 的逗号表示这是一个只有一项的元组。假如六个字符取三个输入，上界是 3，可能的起点就是 0、1、2。起点用 3 时，输入虽然够三个字符，最后一个字符却没有后继可以当标签。

### MyMLP 与 Linear

`MyMLP` 是模型内部逐位置处理特征的子模块。一个位置的**特征向量**是一组一起表示该位置的数。`nn.Linear(2, 3)` 接收最后一维为 2 的向量，每次产生 3 个数。权重表 `W` 有 3 行、2 列，每行负责一个输出。偏置 `b` 是乘加算完之后再加进去的三个数。熟悉 C 的读者可以把每行想成一次两项的累加。

复习时手算过的输入是 `[1, 2]`。第一行权重算 `1×1 + 2×2 + 0 = 5`，第二行算 `1×3 + 2×1 + 1 = 6`，第三行得到 `1×1 + 2×(-1) + 0 = -1`。再放入第二行输入 `[2, 3]`，沿用同一张权重表，就会得到 `[8, 10, -1]`。把所有输入按行摆成矩阵 `X`，这两次计算可以一起写成 `X @ W.T + b`。`@` 做矩阵乘法，二维张量的 `.T` 将行和列调换。

```python
import torch
from torch import nn

layer = nn.Linear(2, 3)
W = torch.tensor([[1., 2.], [3., 1.], [1., -1.]])
b = torch.tensor([0., 1., 0.])
X = torch.tensor([[1., 2.], [2., 3.]])

with torch.no_grad():
    layer.weight.copy_(W)
    layer.bias.copy_(b)

result = layer(X)
print(result.tolist())
assert result.tolist() == [[5., 6., -1.], [8., 10., -1.]]
assert torch.equal(result, X @ W.T + b)
```

`with torch.no_grad():` 让缩进里的赋值过程暂时不记录反向求导所用的信息。`copy_()` 将指定的数值写进已经创建的参数，末尾的下划线表示它会改动调用它的张量。这一步把随机初始化的数换成刚才手算的数。程序输出的两行不会相互影响，因为每个位置都各自用 `W` 和 `b` 算一遍。

回到真正的 `MyMLP.forward()`，可以把原来的一行嵌套调用拆开读。Large 的特征宽度是 384，`linear1` 将每个向量扩到 1536 项，`gelu` 对各项应用已经学过的平滑激活函数，`linear2` 再返回 384 项。激活函数是对数值做变换的函数，GELU 让两层之间出现非线性。输入里的批次维和位置维始终保留。因此输入形状为 `[1,2,384]` 时，内部曾扩到 `[1,2,1536]`，然后回到 `[1,2,384]`。

```python
def forward(self, x):
    expanded = self.linear1(x)
    activated = self.gelu(expanded)
    return self.linear2(activated)
```

### 从“我喜”追到候选分数

**前向传播**就是用当前参数从输入一路算到输出。对照项目的 `MiniGPT.forward(ids)`，只跟“喜”这一行即可。`Embedding` 对整数编号查表并返回一行特征，共有两张表。字符表查“喜”这个字，位置表查下标 1。每个样本都沿用同一组位置向量，PyTorch 在相加时自动沿批次使用这组向量，这种按形状复用同一份数据的规则叫**广播**。

| 阶段 | “我喜”在 Large 中的形状 | 固定下标后得到什么 |
| --- | --- | --- |
| 编码后的 `ids` | `[1,2]` | `ids[0,1]` 是“喜”的编号 |
| 字符向量与位置向量之和 | `[1,2,384]` | `x[0,1]` 是“喜”所在位置的向量 |
| 每个 Transformer 块之后 | `[1,2,384]` | 第二行已经用到“我”提供的前文信息 |
| 输出层 `lm_head` | `[1,2,4372]` | `logits[0,1,:]` 为词表的每个候选字符打一分 |

中间的 `TransformerBlock` 可以分成两次带加法的处理。先对向量做 `LayerNorm`，也就是在单个位置的特征维内计算均值和方差并据此调整数值，再把标准化后的数据送给注意力。注意力返回的也是每个位置 384 个特征，和原向量逐项相加。**残差连接**指的正是把这次计算的结果加回原来的输入。第二次把更新后的向量再次归一化，交给已经熟悉的 MLP，随后加回去。训练时 `Dropout` 会按设定概率随机将部分值置零，方便复算时用 `eval()` 切换到评估模式。

```python
# 展开 TransformerBlock.forward 中的两次加法
normalized = self.ln1(x)
attention_result = self.attention(normalized)
x = x + self.dropout(attention_result)

normalized = self.ln2(x)
mlp_result = self.mlp(normalized)
return x + self.dropout(mlp_result)
```

注意力里先调用三个熟悉的 Linear。**查询 Q**和**键 K**用来给“当前应当参考哪个位置”算分，**值 V**保留该位置实际提供给结果的向量。Large 把宽度 384 分成 6 个注意力头，每个头处理 64 个特征。一个**注意力头**就是一份独立的位置匹配和加权计算。固定一个样本、一个头，可以只看形状为 `[2,64]` 的查询和键。`q @ k.transpose(-2, -1)` 在每个头内得到 `[2,2]` 的打分表。第 1 行第 0 列来自“喜”的查询和“我”的键，这是第一次明确把两个位置放在同一次点积里。点积指对应分量分别相乘再求和。

```python
# 在 MultiHeadAttention.forward 中，只摘出三步
scores = (q @ k.transpose(-2, -1)) / (self.head_size ** 0.5)
weights = scores.masked_fill(~mask, float("-inf")).softmax(dim=-1)
heads = weights @ v
```

**因果掩码**规定每个位置只能看自己和左边的字。对于“我喜”，第一行允许“我”读自身，第二行允许“喜”读“我”和“喜”。`mask` 里允许的位置为 `True`，`~mask` 将每项取反，让 `masked_fill` 把禁止的位置换成负无穷。`softmax` 对分数取指数，再用指数之和归一化为和为 1 的权重，负无穷那一项因此变成 0。然后 `weights @ v` 将“我”和“喜”提供的值向量按相应权重相加。合并各头后，第二行仍是 384 个特征，输出层最后才把它换成 4,372 个候选分数。

这些候选分数叫 `logits`，还没有变成概率。`[0,1,:]` 固定第一条样本、第二个位置，`:` 表示取出词表那一维的全部分数。“欢”是哪一列要查词表。训练时，各个位置都有各自的标签，可以一起用来计算交叉熵，也就是按正确字符得到的概率计算预测损失。续写“我喜”时，程序只用最后一个位置的分数。第一行回答的是读完“我”以后接什么。

### 复算形状与验证结果

下面的小程序用已经配置好的 PyTorch 环境运行，词表和模型规模都缩小了，计算路径仍是项目里的 `MiniGPT`。模型刚创建时使用初始化参数，可以核对张量形状和标签位置。要观察真实训练出的分数，需要在同样的词表与结构下加载检查点。

```python
import torch
from mini_llm_review import MiniGPT

# 手工给小例子约定字符编号，项目训练用自己的固定词表。
vocab = ["我", "喜", "欢", "学", "习"]
stoi = {char: i for i, char in enumerate(vocab)}
ids = torch.tensor([[stoi[char] for char in "我喜"]])
targets = torch.tensor([[stoi[char] for char in "喜欢"]])
model = MiniGPT(5, 8, 4, 2, 1, dropout=0).eval()

with torch.no_grad():
    logits = model(ids)
    print("ids", ids.tolist())
    print("预测形状", tuple(logits.shape))
    print("末行分数形状", tuple(logits[0, -1].shape))
    print("第二个位置的目标", vocab[targets[0, 1].item()])

assert tuple(logits.shape) == (1, 2, 5)
```

最近两次较大的实验用的是同一份约 1,003 万字符的训练文件。这个项目的**检查点**保存训练中某一步的权重、字符表和构建模型所需的配置。两份第 10,000 步的检查点都用固定的 64 个验证窗口，每个窗口有 128 个位置。在 8,192 个目标中，8,168 个有可计分的已知字符。按项目的规则，目标是 `UNK` 的位置不进入平均损失。

| 配置 | 特征宽度 | 层数 | 注意力头数 | 可训练参数 | 固定窗口验证损失 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Large | 384 | 8 | 6 | 17,607,700 | 3.4696 |
| XL | 640 | 10 | 10 | 54,918,932 | 3.2749 |

这两项损失用保存的参数在 GPU 上重新计算，四位小数和检查点一致。XL 在这组验证窗口上的损失更低。沿代码读配置时，注意两者的宽度、层数和头数一起变了，所以表里的差异对应整套配置的变化。从这一轮复习继续时，可以从已经拿到的 `logits` 和 `targets` 接入训练函数，顺着损失、梯度和优化器读下一整个板块。

## CUDA 内核启动与错误检查

### 一个内核中的多份执行

在机器上运行普通 C++ 时，`main()` 在 CPU 上按顺序执行。CUDA C++ 的**内核函数**由 CPU 发起、由 GPU 中的多个线程执行，典型声明是 `__global__ void show()`。`__global__` 表示这个函数可以按 CUDA 内核启动的方式被调用。每个 GPU 线程会执行同一段函数体，但它读到的 `threadIdx.x` 可以不同。

`show<<<1, 7>>>()` 中的尖括号给出启动规模。第一个数是线程块的数量，第二个数是每个块的线程数。**线程块**是能一起协作的线程组。所有块合起来叫**网格**。上面的例子只有一个块、七个线程，块内的 `threadIdx.x` 分别是 0 到 6。每个线程只写一条 `printf`，总共就有七条。如果在内核里再包一个执行七次的 `for`，每个线程都会把自己的那句打印七遍。

CUDA 内核通常是**异步启动**的。CPU 发出运行请求后，可以继续执行下一行。紧接着用 `cudaGetLastError()` 读取最近记录的错误，并清除这次记录。前面的 CUDA 调用都检查过时，就能把这里读到的配置错误定位到本次启动。随后用 `cudaDeviceSynchronize()` 等待 GPU 上已提交的工作完成，并检查执行时发生的问题。编译成功说明源文件能构建成程序，运行时的块数和线程数还要由 CUDA 和设备核对。

### 复现线程块过大的报错

下面是一个完整的 CUDA C++ 小例子。保存为 `check_launch.cu` 后，在项目根目录用 PowerShell 运行 `.\cuda_lab\build.ps1 .\check_launch.cu -Run`。`nvcc` 是 CUDA 的编译器驱动，它负责组织 CUDA 源文件的编译，并调用 Windows 上的 C++ 工具编译主机部分。项目的构建脚本会准备这套工具链。

```cpp
#include <cstdio>
#include <cuda_runtime.h>

__global__ void show()
{
    printf("thread %u\n", threadIdx.x);
}

int main()
{
    cudaDeviceProp info;
    cudaError_t err = cudaGetDeviceProperties(&info, 0);
    if (err != cudaSuccess) {
        std::printf("%s\n", cudaGetErrorString(err));
        return 1;
    }

    std::printf("maxThreadsPerBlock = %d\n", info.maxThreadsPerBlock);
    show<<<1, 7>>>();

    err = cudaGetLastError();
    if (err != cudaSuccess) {
        std::printf("launch: %s\n", cudaGetErrorString(err));
        return 1;
    }

    err = cudaDeviceSynchronize();
    if (err != cudaSuccess) {
        std::printf("run: %s\n", cudaGetErrorString(err));
        return 1;
    }
    return 0;
}
```

`cudaDeviceProp` 是保存设备属性的结构体。`&info` 把这个变量的地址交给 CUDA，函数成功后可以读取 `info.maxThreadsPerBlock`。`cudaError_t` 是记录 CUDA 调用返回状态的类型，`cudaSuccess` 表示调用成功。`cudaGetErrorString(err)` 将错误码转换为可以打印的文字。`std::printf` 在 CPU 端打印，核函数中的 `printf` 则由 GPU 线程执行。几行线程日志的顺序不参与判断，只核对编号有没有覆盖 0 到 6。

本机查询的每块最大线程数为 1024。将例子中的启动配置改成 `show<<<1, 2048>>>()`，仍可编译，运行时会在启动检查处看到 `invalid configuration argument`。项目里的 `00_begin.cu` 就保留了这次问题。调试时可以先看这一行有没有报告启动成功，再检查核函数中的下标和输出。官方接口说明见 [CUDA 运行时错误处理](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__ERROR.html)。

## CUDA 的二维矩阵乘法

### 线程坐标与矩阵下标

原来的向量加法只有一个下标。处理二维矩阵时，先规定 `x` 表示列、向右增加，`y` 表示行、向下增加。CUDA 提供的是三维坐标里的 `x`、`y`、`z`，行列的对应由程序中的这项约定决定。`dim3` 是一种保存这三个方向数值的类型。`dim3 threads(3, 2)` 表示每块有 3 列、2 行线程，未写的 `z` 默认为 1。`threadIdx` 是线程在本块内的位置，`blockIdx` 是块在整个网格中的位置，`blockDim` 是每个块在各方向的尺寸。

```cpp
int col = blockIdx.x * blockDim.x + threadIdx.x;
int row = blockIdx.y * blockDim.y + threadIdx.y;
```

如果块坐标是 `(1,0)`，线程块的横向宽度为 3，那么这一块的第一列从 `1×3=3` 开始。本块中横坐标为 0 的线程得到全局列下标 3，横坐标为 1 的线程得到列下标 4。注意书写顺序。坐标常写成 `(x,y)`，矩阵元素写成 `C[row][col]`，所以坐标 `(3,1)` 对应 `C[1][3]`。

项目把矩阵排成一段连续的显存。先按行存完上一行，再存下一行，这叫**按行连续存储**。一个有 `cols` 列的矩阵中，元素 `A[row][col]` 对应连续数组的 `row * cols + col`。前面有 `row` 个完整行，每个完整行占 `cols` 个元素。复习时算过一个例子，200 列的矩阵中，行下标 3、列下标 5 对应 `3×200+5=605`。把行数乘进去，即使仍在数组范围内，也可能访问到另一个元素。

### M、K、N 与三个数组的跨度

项目的 `02_blockandthread.cu` 使用 `A[M,K]` 乘 `B[K,N]`，结果 `C[M,N]`。`M` 是 A 和 C 的行数，`N` 是 B 和 C 的列数，`K` 是完成一次点积需要乘多少对数。A 有 3 列、B 有 4 列，访问它们时每经过一整行需要跨过的元素数不同。

| 矩阵 | 本练习的形状 | 元素在线性数组里的位置 |
| --- | --- | --- |
| A | `2×3` | `row * K + k` |
| B | `3×4` | `k * N + col` |
| C | `2×4` | `row * N + col` |

一个线程固定输出的 `row` 和 `col`。比如计算 `C[1][2]` 时，A 固定第二行 `[4,5,6]`，B 固定第三列 `[9,13,17]`。这时 `k` 从 0 变到 2，依次访问这一行及这一列的三个数。乘积为 36、65、102，累加得到 203。代码里的 `sum` 是每个线程自己的普通局部变量，各线程分别累加到各自的 `sum`。

这和二维矩阵相加的分工相同，一个线程负责一个输出位置。相加时只从 A、B 的相同下标各读一个数。相乘时，每个输出还要用一个 `for` 循环沿 `K` 维做点积。两个操作都先根据 `C` 的行数和列数确定需要覆盖哪些位置。

下面的程序沿项目例程运行一遍。`cudaMalloc` 在显卡上为数组分配连续空间，接收保存设备地址的指针变量地址和字节数。`cudaMemcpy` 依次接收目的地址、源地址、字节数与传输方向。数组存多少个元素与一次复制多少字节要分开计算。`sizeof(int)` 给出每项字节数。在主机上这样直接声明的数组可用 `sizeof(a)` 得到整段数组的字节数，用来和 `M * K * sizeof(int)` 对照。下面的 `check()` 会检查每次调用返回的状态，遇到错误就打印原因并结束这个练习。

```cpp
#include <cstdio>
#include <cstdlib>
#include <cuda_runtime.h>

void check(cudaError_t status)
{
    if (status != cudaSuccess) {
        std::fprintf(stderr, "%s\n", cudaGetErrorString(status));
        std::exit(1);
    }
}

__global__ void matmul(const int *a, const int *b, int *c,
                       int M, int K, int N)
{
    int col = blockIdx.x * blockDim.x + threadIdx.x;
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    if (row < M && col < N) {
        int sum = 0;
        for (int k = 0; k < K; ++k) {
            sum += a[row * K + k] * b[k * N + col];
        }
        c[row * N + col] = sum;
    }
}

int main()
{
    int M = 2, K = 3, N = 4;
    int a[6] = {1, 2, 3, 4, 5, 6};
    int b[12] = {7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18};
    int c[8];
    int *d_a, *d_b, *d_c;

    check(cudaMalloc(&d_a, sizeof(a)));
    check(cudaMalloc(&d_b, sizeof(b)));
    check(cudaMalloc(&d_c, sizeof(c)));
    check(cudaMemcpy(d_a, a, sizeof(a), cudaMemcpyHostToDevice));
    check(cudaMemcpy(d_b, b, sizeof(b), cudaMemcpyHostToDevice));

    dim3 threads(3, 2);
    dim3 blocks((N + threads.x - 1) / threads.x,
                (M + threads.y - 1) / threads.y);
    matmul<<<blocks, threads>>>(d_a, d_b, d_c, M, K, N);

    check(cudaGetLastError());
    check(cudaMemcpy(c, d_c, sizeof(c), cudaMemcpyDeviceToHost));

    for (int row = 0; row < M; ++row) {
        for (int col = 0; col < N; ++col) {
            std::printf("%d ", c[row * N + col]);
        }
        std::printf("\n");
    }

    check(cudaFree(d_a));
    check(cudaFree(d_b));
    check(cudaFree(d_c));
    return 0;
}
```

读启动规模时，把列和行分开算。列数 `N=4`，块宽为 3，因此用 `(4+3-1)/3=2` 得到 2 个块。整数除法会舍去小数，这个式子让有余数时向上取整。行数 `M=2`，块高为 2，纵向只需要 1 个块。每块 6 个线程，总共启动 12 个，写结果的只有 8 个。第二个块中全局列下标为 4 或 5 的线程，由 `row < M && col < N` 拦下。`&&` 要求两个条件都成立。把结果复制回主机后，按 C 的行宽 4 逐行打印。实测输出如下。

```text
74 80 86 92
173 188 203 218
```

### 分块累加的顺序

计算结果的一个元素要用到 A 的整行和 B 的整列，这个判断是对的。引入**分块**时，可以沿共同的 `K` 维把乘积拆成几轮，一轮只处理当前那段。比如有四对数 `1×1、2×2、3×3、4×4`，每轮处理两对。第一轮得到 5，第二轮增加 25，最后仍是 30。每轮只要保留自己的部分数据和当前总和，四对乘法都要算。

```cpp
int row_values[4] = {1, 2, 3, 4};
int col_values[4] = {1, 2, 3, 4};
int sum = 0;
for (int tile = 0; tile < 2; ++tile) {
    for (int k = 0; k < 2; ++k) {
        int index = tile * 2 + k;
        sum += row_values[index] * col_values[index];
    }
}
// sum = 5 + 25 = 30
```

这次把分块的数学顺序和项目的朴素内核放在一起复习。不同线程算同一行 C 时会用到相同的 A 行，算同一列 C 时会用到相同的 B 列。看出这两处数据可以复用，便能理解为什么后面会需要一种让同一块线程共同读取的数据区域。

## 共享内存与单块归约

### 同一块里的线程共用一个数组

`__shared__ int s[32]` 声明一块**共享内存**。同一个线程块的所有线程都能访问这块区域，每个块有自己的一份 `s`。线程内部的 `tid` 和矩阵乘法里的 `sum` 则是普通局部变量，每个线程单独保存。看清哪个变量是多人共用的，才知道两条赋值会不会写到同一个地方。

在 `04_shared.cu` 里启动一个块、32 个线程。每个线程先用自己的编号给 `s[tid]` 写入 `(tid+1)*10`，因此数组里是 10、20、30 一直到 320。接下来要读取其他线程写进 `s` 的数。`__syncthreads()` 是一道块内**同步屏障**。同一块的线程先到达这一行，完成此前的共享数据写入，再一起进入下一步，确保后面的读能看到前一阶段写入的值。

### 步长与参加加法的线程

把一组数最后合成一个结果叫**归约**。求和就是一种归约。先在纸上用八个数试一次。第一次把后一半加到前一半，`s[0]` 加 `s[4]`，`s[1]` 加 `s[5]`，以此类推。四次加法留下四个有效的部分和。第二轮只在前四项内把后两项折到前两项，最后再把两个部分和相加。

| 阶段 | 相加的下标间隔 | 累加后保留的有效数 |
| --- | ---: | --- |
| 初始 |  | 10、20、30、40、50、60、70、80 |
| 第一轮 | 4 | 60、80、100、120 |
| 第二轮 | 2 | 160、200 |
| 第三轮 | 1 | 360 |

代码用 `stride` 记录这一轮相加的下标间隔。第一轮需要把整个块拆成两半，初值自然是 `blockDim.x / 2`。在一个 32 线程的块里，所有线程看到的 `blockDim.x` 都是 32，于是大家的步长都从 16 开始。`threadIdx.x` 是每个线程自己的编号，用于规定谁来执行加法。如果用 `threadIdx.x / 2` 作为步长，每个线程会得到不同的轮次，像线程 0 和 1 甚至会从 0 开始，一开始就不进循环。

### 每轮同步与改错

原来手写三轮时，有一处把最后的 `s[0] += s[1]` 留在 `if` 外面。此时所有线程都可能向 `s[0]` 写入，这叫**数据竞争**，也就是多个线程并发访问同一个位置，其中至少有一个在写，并且没有建立正确的执行顺序。即使偶尔打印出正确数字，这个结果也不能保证。最后一次加法和打印应该由线程 0 完成。循环版用 `tid < stride` 一并解决这件事，当 `stride=1` 时只有 `tid=0` 满足条件。

另一处是 `for` 的更新项。`stride / 2` 算出了一个值，却没有写回变量。整数步长仍然停在 16，循环就出不去。`stride /= 2` 等价于 `stride = stride / 2`，执行更新后的顺序是 16、8、4、2、1、0。到 0 时，`stride > 0` 为假，所有线程一起结束循环。

同步应该放在条件的外面。第一轮只有编号 0 到 15 的线程写新的部分和，第 16 到 31 号线程也得走到同一个屏障。下一轮才可以读上一步产生的结果。如果将 `__syncthreads()` 放进 `if(tid < stride)`，一部分线程到达屏障，另一部分跳过它。这会破坏同一块同步的要求，程序可能挂起或得到错误结果。CUDA 指南里的说明见 [线程块同步与共享内存](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#thread-block-synchronization)。

```cpp
#include <cstdio>
#include <cuda_runtime.h>

__global__ void sum_block()
{
    __shared__ int s[32];

    int tid = threadIdx.x;
    s[tid] = (tid + 1) * 10;
    __syncthreads();

    for (int stride = blockDim.x / 2; stride > 0; stride /= 2) {
        if (tid < stride) {
            s[tid] += s[tid + stride];
        }
        __syncthreads();
    }

    if (tid == 0) {
        printf("%d\n", s[0]);
    }
}

int main()
{
    sum_block<<<1, 32>>>();
    cudaError_t err = cudaGetLastError();
    if (err == cudaSuccess) {
        err = cudaDeviceSynchronize();
    }
    if (err != cudaSuccess) {
        std::printf("%s\n", cudaGetErrorString(err));
        return 1;
    }
    return 0;
}
```

这份例程按当前练习固定启动一个块和 32 个线程。用等差数列在 CPU 上复核，`10+20+…+320 = 32×(10+320)/2 = 5280`，与运行结果相同。复习时可以逐轮只追线程 0，写出它读了哪两个下标和新得到的部分和。然后再选一个本轮没有参与加法的线程，确认它也会到同步点。原理和例题可以接着读[大模型基本原理学习笔记](https://eaglecoder.cn/#note/llm-learning)。
