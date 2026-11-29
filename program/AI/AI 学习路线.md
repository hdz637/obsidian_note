> [!info] 目标：**从 Python 零基础到能训练模型、能把模型部署成服务**
> 节奏：按周推进，不追求速成；每阶段都有「能跑出来的东西」。
> 环境：Python 3.13 + uv + PyTorch 2.15；Mac 可用 MPS，NVIDIA 用 CUDA，没显卡就先用 CPU/云 GPU。
> 配套笔记：[[Python 学习笔记]]、[[模型训练 学习笔记]]、[[模型部署 学习笔记]]、[[uv 使用指南]]。

**目录**

- [[#一、先想清楚：训练与部署的分工]]
- [[#二、需要哪些前置知识]]
- [[#三、六阶段路线]]
- [[#四、16 周时间表]]
- [[#五、硬件与云 GPU]]
- [[#六、项目阶梯]]
- [[#七、常见误区]]
- [[#八、资源]]

---

# 一、先想清楚：训练与部署的分工

| 环节 | 做什么 | 产出 |
|---|---|---|
| 数据 | 收集、清洗、标注、划分 | 训练集/验证集/测试集 |
| 训练 | 选模型、写训练循环、调参 | 权重文件（checkpoint） |
| 评估 | 指标、误差分析、对比实验 | 模型报告 |
| 导出 | TorchScript/ONNX/量化 | 可部署的模型文件 |
| 部署 | API/批处理/边缘、容器、监控 | 在线服务 |

> [!warning] 训练不是全部
> 业务里 70% 的时间在数据和部署；模型结构反而经常是现成的（ResNet、BERT、Qwen）。
> 先把「数据 → 训练 → 推理」跑通，再谈 SOTA。

## 1.1 三种学习目标

| 目标 | 你需要重点学 |
|---|---|
| 做业务应用（推荐先走） | 预训练模型微调 + 推理部署 + API |
| 做算法研究 | 数学、论文、从零实现、实验设计 |
| 做 LLM 应用 | Prompt/RAG/Agent + vLLM 部署 + 轻量微调 |

本路线偏「工程落地」：能训练、能部署、能排错。

---

# 二、需要哪些前置知识

## 2.1 Python

| 内容 | 程度 |
|---|---|
| 语法、函数、类、异常、文件 | 熟练 |
| list/dict/set/推导式 | 熟练 |
| 类型注解、虚拟环境、包管理 | 会用 |
| NumPy/Pandas | 能读数据、做简单处理 |

不熟先看 [[Python 学习笔记]]。

## 2.2 数学

不用一上来啃完高数线代，够用即可：

| 主题 | 用到的地方 | 建议 |
|---|---|---|
| 向量/矩阵、点积、矩阵乘法 | 张量运算、线性层 | 必须 |
| 导数、偏导、链式法则 | 反向传播 | 必须理解概念 |
| 概率、期望、交叉熵 | 损失函数、分类 | 必须 |
| 梯度下降、学习率 | 优化器 | 必须 |
| 特征值/SVD | PCA、降维 | 用到再补 |

> [!tip] 先「会用」再「推导」
> 能解释「梯度是什么、为什么要乘学习率、交叉熵在算什么」就够了；推导可以后面补。

## 2.3 机器学习基础

- 监督/无监督/强化学习区别
- 训练集/验证集/测试集
- 过拟合/欠拟合
- 损失函数、优化器、学习率
- 准确率/精确率/召回率/F1/AUC
- 交叉验证、数据泄漏

这些在 [[模型训练 学习笔记]] 开头也会讲。

---

# 三、六阶段路线

## 阶段 0：Python 与数据（2～3 周）

- 装 uv、Python 3.13、Jupyter。
- 语法、函数、类、异常、文件。
- NumPy：数组、形状、广播、向量化。
- Pandas：读取 CSV、筛选、分组、合并。
- Matplotlib：画 loss/accuracy 曲线。

**产出**：用 Pandas 分析一份 CSV，画 3 张图。

## 阶段 1：机器学习基础（2～3 周）

- 线性回归、逻辑回归（手写梯度下降）。
- 损失、正则化、过拟合。
- 决策树/随机森林（了解）。
- 评估指标与混淆矩阵。
- scikit-learn 跑通一个分类任务。

**产出**：泰坦尼克/鸢尾花分类，写一份实验报告。

## 阶段 2：PyTorch 训练（3～4 周）

- Tensor、autograd、`nn.Module`。
- Dataset/DataLoader、transforms。
- 训练循环：forward/loss/backward/step。
- 保存/加载、验证、早停。
- CNN 跑 MNIST/CIFAR-10。
- 迁移学习（ResNet）。

**产出**：CIFAR-10 分类器，验证集准确率 ≥ 85%，有训练曲线。

## 阶段 3：一个方向深入（3～4 周）

二选一：

**CV**：ResNet、数据增强、目标检测（YOLO 了解）、分割（了解）。

**NLP/LLM**：Tokenizer、Transformer、BERT 微调、Qwen/Llama 微调（LoRA）。

**产出**：用自己的数据微调一个模型，和 baseline 对比。

## 阶段 4：训练工程（2～3 周）

- 混合精度（AMP）、梯度累积。
- 显存优化、checkpoint。
- 多卡 DDP（了解/单机多卡跑通）。
- 实验管理（TensorBoard/W&B）。
- 超参搜索（简单网格）。

**产出**：训练脚本支持 config、断点续训、日志。

## 阶段 5：部署（3～4 周）

- FastAPI 推理服务。
- TorchScript/ONNX 导出。
- Docker（CPU/GPU）。
- 批处理、并发、超时。
- Triton / vLLM。
- 监控与压测。

**产出**：把阶段 2/3 的模型部署成 API，压测出 QPS/P99。

## 阶段 6：LLM 应用（可选，4 周+）

- Prompt 工程、结构化输出。
- RAG：切分、向量化、检索、重排。
- Agent/工具调用。
- vLLM 部署、量化。
- 评测与安全。

**产出**：一个带知识库的问答服务。

---

# 四、16 周时间表

> 每周 6～8 小时；上班族可以拉长到 24 周。

| 周 | 主题 | 交付 |
|---|---|---|
| 1 | Python 语法 + 环境 | 能跑脚本/Notebook |
| 2 | NumPy/Pandas | CSV 分析报告 |
| 3 | 机器学习概念 + 线性/逻辑回归 | 手写梯度下降 |
| 4 | 评估指标 + sklearn | 分类项目 |
| 5 | PyTorch Tensor/autograd | 张量练习 |
| 6 | nn.Module/DataLoader | 线性回归/MLP |
| 7 | 训练循环 + 保存加载 | MNIST 训练 |
| 8 | 过拟合/正则/早停 | 对比实验 |
| 9 | CNN | CIFAR-10 |
| 10 | 迁移学习 | ResNet 微调 |
| 11 | 数据增强/调参 | 提升指标 |
| 12 | 混合精度/梯度累积 | 显存优化 |
| 13 | 导出 ONNX/TorchScript | 推理脚本 |
| 14 | FastAPI 服务 | 本地 API |
| 15 | Docker + 压测 | 容器化部署 |
| 16 | 复盘 + 项目 | 写 README/报告 |

---

# 五、硬件与云 GPU

## 5.1 本地

| 硬件 | 能做 |
|---|---|
| Mac Apple Silicon（M 系列） | PyTorch MPS，跑 CNN/小模型微调；大模型吃力 |
| NVIDIA（8GB+） | CUDA，主流训练 |
| 无独显 | CPU 跑小数据集/推理；训练很慢 |

检查：

```python
import torch
print(torch.__version__)
print("cuda:", torch.cuda.is_available())
print("mps:", torch.backends.mps.is_available())
print("device count:", torch.cuda.device_count())
```

## 5.2 云 GPU

| 平台 | 特点 |
|---|---|
| AutoDL | 国内便宜，按小时 |
| RunPod | 海外，卡型多 |
| Colab | 免费/Pro，适合入门 |
| AWS/GCP/Azure | 企业级，贵 |

> [!warning] 先白嫖/小钱试
> 训练大模型前先算成本：A100 每小时几美元到几十元，跑几天就是几千。
> 先用小模型/小数据跑通，再放大。

## 5.3 显存估算（粗略）

```
显存 ≈ 参数量 × 精度字节 × 4（权重+梯度+优化器状态+激活）
```

7B 模型全量微调（fp16 + Adam）通常要 80GB+；LoRA/QLoRA 可降到 16～24GB。

---

# 六、项目阶梯

| 难度 | 项目 | 学到 |
|---|---|---|
| ★ | 手写线性回归 | 梯度下降 |
| ★ | MNIST 分类 | 训练循环 |
| ★★ | CIFAR-10 + 数据增强 | CNN/调参 |
| ★★ | 猫狗分类（迁移学习） | 预训练模型 |
| ★★★ | 文本分类（BERT 微调） | Tokenizer/Transformer |
| ★★★ | 目标检测（YOLO） | 检测框/指标 |
| ★★★★ | LLM LoRA 微调 | PEFT/显存优化 |
| ★★★★ | FastAPI + ONNX 部署 | 工程化 |
| ★★★★★ | vLLM + RAG 服务 | LLM 部署 |

---

# 七、常见误区

| 误区 | 现实 |
|---|---|
| 一上来学 Transformer/大模型 | 先跑通 MLP/CNN，理解训练循环 |
| 只看视频不写代码 | 必须自己调通、报错、修 |
| 追求 100% 准确率 | 先看数据泄漏/分布/指标 |
| 忽略验证集 | 过拟合到测试集 |
| 训练完直接上线 | 还要导出、压测、监控 |
| 觉得 GPU 越大越好 | 数据/模型/显存匹配更重要 |
| 不做版本管理 | 模型/数据/配置都要版本化 |
| 用测试集调参 | 最终指标会虚高 |

---

# 八、资源

## 8.1 课程

- 吴恩达《Machine Learning》《Deep Learning Specialization》
- 李沐《动手学深度学习》（d2l.ai）
- fast.ai Practical Deep Learning
- Stanford CS231n（CV）、CS224n（NLP）

## 8.2 文档

- PyTorch：<https://pytorch.org/docs/>
- Hugging Face：<https://huggingface.co/docs>
- FastAPI：<https://fastapi.tiangolo.com/>
- ONNX：<https://onnx.ai/>
- vLLM：<https://docs.vllm.ai/>

## 8.3 工具

- uv（包管理）
- JupyterLab
- TensorBoard / W&B
- DVC（数据版本）
- Docker

> [!success] 最后
> 这条路没有捷径：**跑通一个项目，比看完十门课有用**。
> 每周固定时间，写代码、跑实验、记录结果；三个月后你会感谢现在的自己。
