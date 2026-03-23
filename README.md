

# Qwen + LoRA 指令微调（Google Colab）

在无本地 GPU 时，于 **Google Colab** 上对 **Qwen2.5-0.5B-Instruct** 做 **LoRA 监督微调**，数据为 **Alpaca** 子集（约 1000 条），产出可下载的 **LoRA 适配器**。

## 环境

- **Google Colab**，运行时选择 **GPU**（建议 T4 或更高）。
- 可选：**挂载 Google Drive**，将工作目录设为 `MyDrive/qwen_lora_colab/`，避免断连后文件丢失。

## 使用步骤

1. 将 `colab_qwen_lora.ipynb` 上传 Colab。
2. **运行时 → 更改运行时类型 → 硬件加速器 → GPU**。
3. 自上而下执行单元格：安装依赖 →（可选）挂载 Drive → 写入 `config.py` / `data_prep.py` / `train_lora.py` / `inference.py` →（可选）Hugging Face 登录 → **训练** → 试推理 →（可选）打包下载 zip。

## 主要配置（见写入的 `config.py`）

| 项 | 默认值 |
|----|--------|
| 基座模型 | `Qwen/Qwen2.5-0.5B-Instruct` |
| 数据集 | `tatsu-lab/alpaca`，子集约 **1000** 条 |
| Epoch | **2** |
| LoRA | `r=16`, `alpha=32`，目标模块为 attention / MLP 中若干 `*_proj` |

## 产出

- 训练结果目录：`{工作目录}/outputs/qwen-lora-alpaca/`（adapter、tokenizer 等）。
- 最后一格可将该目录打成 **zip** 下载；体积一般为 **MB 级**（仅为 LoRA，不含完整基座）。

## 本地或他处加载

需 **同一基座** + **解压后的 adapter 目录**，使用 `transformers` + `peft`：`AutoModelForCausalLM.from_pretrained` → `PeftModel.from_pretrained(model, adapter_path)`。

## 运行截图
### 依次执行各个cell
<img width="2559" height="1245" alt="屏幕截图 2026-03-23 114552" src="https://github.com/user-attachments/assets/17e29cea-832f-4faa-8ce5-9282923ccd17" />
<img width="2391" height="956" alt="屏幕截图 2026-03-23 114627" src="https://github.com/user-attachments/assets/b391912c-dc6b-4a13-9469-2b51d4c25c2d" />


#### cell6 训练
<img width="2349" height="1070" alt="屏幕截图 2026-03-23 114657" src="https://github.com/user-attachments/assets/76b5b84b-7ff6-4e32-b75d-985b8f9d42b5" />



#### 测试
<img width="2407" height="382" alt="屏幕截图 2026-03-23 141341" src="https://github.com/user-attachments/assets/cc9723fd-0511-406c-8cc8-b91a74577e41" />


#### 打包
<img width="2396" height="624" alt="屏幕截图 2026-03-23 141542" src="https://github.com/user-attachments/assets/60b184d2-4b9a-45e7-bfeb-06e45bfdf616" />


<img width="521" height="209" alt="屏幕截图 2026-03-23 141552" src="https://github.com/user-attachments/assets/6624763c-4a46-4325-b487-1277432d292b" />

