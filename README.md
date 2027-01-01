# 文笔 Wenbi

基于千问的中文文学创作微调权重。这里保存 13 个命名版本和 2 份实验对照。按底座与版本分目录，旧权重保留原始字节。

**本轮试读**　[0.10](weights/qwen3-8b/v0.10) 练习前提改变后的动作，[0.10.1](weights/qwen3-8b/v0.10.1) 另做了句尾校正。对照时可用 [0.9](weights/qwen3-8b/v0.9) 作为本轮起点，[0.5](weights/qwen3-8b/v0.5) 作为早期跨文体基准。版本号只表示迭代顺序。

[机器可读版本索引](versions.json) · [文件校验值](SHA256SUMS) · [底座归属](NOTICE.txt) · [许可](LICENSE)

## Qwen3 8B

每个版本均包含该分支累积的 LoRA 参数。选一个文件，直接配合原始底座使用。**一次只加载一份，倍率为 1。** 不要叠加历史适配器，也不要加在已合并的文笔模型上。

| 版本 | 训练起点 | 用途 | 说明 | 文件 |
|---|---|---|---|---|
| [0.10.1](weights/qwen3-8b/v0.10.1) | [0.10](weights/qwen3-8b/v0.10) | 文风实验 | 额外校正旧稿中过度解释的句尾，同时复习文学原作。 | [GGUF](weights/qwen3-8b/v0.10.1/Wenbi-0.10.1-LoRA.gguf) |
| [0.10](weights/qwen3-8b/v0.10) | [0.9](weights/qwen3-8b/v0.9) | 逻辑实验 | 每步同时训练一对前提相反的场景和一段中文原作。 | [GGUF](weights/qwen3-8b/v0.10/Wenbi-0.10-LoRA.gguf) |
| [0.9](weights/qwen3-8b/v0.9) | [0.8](weights/qwen3-8b/v0.8) | 实验版 | 练习原作里人物、时间、物件和语气的局部变化。 | [GGUF](weights/qwen3-8b/v0.9/Wenbi-0.9-LoRA.gguf) |
| [0.8](weights/qwen3-8b/v0.8) | [0.5](weights/qwen3-8b/v0.5) | 实验版 | 独立从 0.5 补练相反条件下的判断，保留文学段落练习。 | [GGUF](weights/qwen3-8b/v0.8/Wenbi-0.8-LoRA.gguf) |
| [0.7L](weights/qwen3-8b/v0.7L) | [0.7](weights/qwen3-8b/v0.7) | 对照分支 | 沿 0.7 补练条件判断，用于与 0.8 比较。 | [GGUF](weights/qwen3-8b/v0.7L/Wenbi-0.7L-LoRA.gguf) |
| [0.7](weights/qwen3-8b/v0.7) | [0.5](weights/qwen3-8b/v0.5) | 实验版 | 从 0.5 重新出发，对照继续叙述与适时收笔。 | [GGUF](weights/qwen3-8b/v0.7/Wenbi-0.7-LoRA.gguf) |
| [0.6](weights/qwen3-8b/v0.6) | [0.5](weights/qwen3-8b/v0.5) | 实验版 | 训练人物视角和议论，历史跨文体复测出现退步。 | [GGUF](weights/qwen3-8b/v0.6/Wenbi-0.6-LoRA.gguf) |
| [0.5](weights/qwen3-8b/v0.5) | [0.4](weights/qwen3-8b/v0.4) | 基准版 | 扩展戏剧、散文、诗歌等文体，便于和后续分支比较。 | [GGUF](weights/qwen3-8b/v0.5/Wenbi-0.5-LoRA.gguf) |
| [0.4](weights/qwen3-8b/v0.4) | [0.3.1](weights/qwen3-8b/v0.3.1) | 实验版 | 对照开放收尾、停在动作中途与完整交代。 | [GGUF](weights/qwen3-8b/v0.4/Wenbi-0.4-LoRA.gguf) |
| [0.3.1](weights/qwen3-8b/v0.3.1) | [0.3](weights/qwen3-8b/v0.3) | 校正版 | 校正 0.3 的重复和格式问题，仍倾向把故事收圆。 | [GGUF](weights/qwen3-8b/v0.3.1/Wenbi-0.3.1-LoRA.gguf) |
| [0.3](weights/qwen3-8b/v0.3) | [0.2](weights/qwen3-8b/v0.2) | 中间版 | 尝试写困境与失败。部分回答出现身份自述和标点循环。 | [GGUF](weights/qwen3-8b/v0.3/Wenbi-0.3-LoRA.gguf) |
| [0.2](weights/qwen3-8b/v0.2) | Qwen3 | 8B 起点 | 切换到 8B，练习小说中的动作和对白。 | [GGUF](weights/qwen3-8b/v0.2/Wenbi-0.2-LoRA.gguf) |

### 分支关系

```text
Qwen3-8B
└─ 0.2 → 0.3 → 0.3.1 → 0.4 → 0.5
                              ├─ 0.6
                              ├─ 0.7 → 0.7L
                              └─ 0.8 → 0.9 → 0.10 → 0.10.1
```

### 在 llama.cpp 中试用

下载 [Qwen3-8B-Q4_K_M.gguf](https://huggingface.co/Qwen/Qwen3-8B-GGUF/resolve/7c41481f57cb95916b40956ab2f0b139b296d974/Qwen3-8B-Q4_K_M.gguf)，在仓库根目录运行。下例使用 llama.cpp b13683，并只监听本机。写作时可关闭思考模式。

```bash
llama-server -m /path/to/Qwen3-8B-Q4_K_M.gguf \
  --lora weights/qwen3-8b/v0.10.1/Wenbi-0.10.1-LoRA.gguf \
  --host 127.0.0.1 --port 18682 -c 8192
```

示例题面

> 街角小店最后一天营业。母亲从玻璃门上揭下“欢迎光临”，女儿把“光”字贴在自己额头上。写一段活泼的小说，约七十字，写到母亲看见后的第一个动作或第一句话就停。

## Qwen3 0.6B

| 版本 | 训练起点 | 用途 | 说明 | 文件 |
|---|---|---|---|---|
| [0.1](weights/qwen3-0.6b/v0.1) | Qwen3 | 第 66 步 | 早期小模型，八种笔调。复现当时的主版本用半强度。 | [PEFT](weights/qwen3-0.6b/v0.1/adapter_model.safetensors) · [配置](weights/qwen3-0.6b/v0.1/adapter_config.json) |

小模型单独使用 [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B/tree/c1899de289a04d12100db370d81485cdf75e47ca)，需要同一目录下的 `adapter_model.safetensors` 和 `adapter_config.json`。使用 PEFT 加载原始 LoRA，主版本在推理时另外设置 0.5 倍。完整强度为 1。不同精度和量化方式的输出可能有差别。

```python
from transformers import AutoModelForCausalLM
from peft import PeftModel
from peft.tuners.lora.layer import LoraLayer

base = AutoModelForCausalLM.from_pretrained(
    "Qwen/Qwen3-0.6B", revision="c1899de289a04d12100db370d81485cdf75e47ca"
)
model = PeftModel.from_pretrained(base, "weights/qwen3-0.6b/v0.1")
for layer in model.modules():
    if isinstance(layer, LoraLayer):
        layer.set_scale("default", 0.5)
model.eval()
```

## 额外对照

| 版本 | 训练起点 | 用途 | 说明 | 文件 |
|---|---|---|---|---|
| [0.1-step132](comparisons/qwen3-0.6b/v0.1-step132) | Qwen3 | 第 132 步 | 0.1 训练后期的对照，独立加载。 | [PEFT](comparisons/qwen3-0.6b/v0.1-step132/adapter_model.safetensors) · [配置](comparisons/qwen3-0.6b/v0.1-step132/adapter_config.json) |
| [0.6-full](comparisons/qwen3-8b/v0.6-full) | [0.5](weights/qwen3-8b/v0.5) | 全量更新对照 | 0.6 未折减的 LoRA 更新，未通过停笔筛选。 | [GGUF](comparisons/qwen3-8b/v0.6-full/Wenbi-0.6-full-LoRA.gguf) |

第 132 步和第 66 步来自同一轮训练。0.6-full 与 0.6 来自同一组更新，两者都是独立适配器。

## 校验与范围

从仓库根目录运行 `sha256sum -c SHA256SUMS` 可核对全部权重和 PEFT 配置。单独下载时，在文件页面选择 **Download raw file**，再对照索引中的 SHA-256。8B 底座的校验值见 [versions.json](versions.json)。

仓库仅分发微调增量、配置与说明。底座需另行获取。生成结果可能有事实错位、人物混淆、语体雷同、提前结束或超出指定结尾等问题。语料原文、私人文档、访客记录、训练缓存和未命名的临时优化步骤均未发布。
