# cifar10-git-practice

- **班级**：机器（科创）241
- **姓名**：范子宁
- **学号**：32407700115

第一次课 GitHub 入门实操的练习仓库：用 PyTorch Tutorials 的《Training a Classifier》
笔记本练习本地修改、提交、推送，以及网页端修改后的 fetch / pull 同步。

## 仓库首页

https://github.com/fanzining1234/cifar10-git-practice

## 文件说明

| 文件 | 说明 |
|---|---|
| `cifar10_tutorial.ipynb` | PyTorch Tutorials《Training a Classifier》原始笔记本，已在 Jupyter 中逐格运行并保存执行输出 |
| `LICENSE` | PyTorch Tutorials 仓库的 BSD 3-Clause 许可证，原样保留 |
| `notes.md` | 实验记录，随运行结果与网页端追加的错例记录更新 |
| `cifar_net.pt` | 训练后的模型权重（251 KB），供复算测试集准确率 |
| `.gitignore` | 排除 `data/` 数据集与缓存，避免把 163 MB 数据提交进仓库 |

## 运行环境

- Python 3.13，PyTorch 2.6.0 + CUDA 12.4，torchvision 0.21.0
- 数据集 CIFAR-10 放在 `./data`，未纳入版本管理（体积 163 MB）

## 本次运行的主要结果

| 项目 | 数值 |
|---|---|
| 输入张量形状 | `(4, 3, 32, 32)`（batch = 4，通道 × 高 × 宽） |
| 测试集正确数 / 总数 | 5398 / 10000（53.98%） |
