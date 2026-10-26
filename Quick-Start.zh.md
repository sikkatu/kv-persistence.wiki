> [English](Quick-Start) | [Русский](Quick-Start.ru) | **中文**

# 快速开始

一条直线路径：安装 → 配置 → 启动 → 验证。所有命令都可以直接复制执行；
需要手动填写的只有一行模型版本号 —— 获取命令已给出。

所有命令在带 GPU（以及存放缓存的 NVMe）的主机上、以运行 Docker 的用户身份执行。
不在 Docker 内，不在其他机器上。下面的 `REPO` 是克隆目录 —— 命令中明确写出，
无需额外补充。

## 0. 前提条件

* Debian 主机，配备 4× RTX PRO 6000、Docker、固定的 vLLM 镜像和
  MiMo-V2.6-Pro 本地模型目录。
* 本地 NVMe 可用空间不少于缓存预算（默认 750 GB；上限 1 TB）。
* `sikkatu/recipes` 的生产配方已在磁盘上（启动脚本读取其 `tp4.env`；
  配方本身不会被修改）。

## 1. 克隆仓库

```bash
git clone https://github.com/sikkatu/kv-persistence ~/kv-persistence
cd ~/kv-persistence
REPO=~/kv-persistence
```

## 2. 配置缓存

```bash
cp "$REPO/configs/generic/cache.env" "$REPO/configs/generic/cache.env.local"
```

副本中的 `KVP_CACHE_ROOT`（默认 `/var/lib/kv-persistence/l2`）是缓存的 NVMe
路径。若 NVMe 就在该位置，保持默认；否则将这一行改为 NVMe 路径。
`KVP_CACHE_BUDGET_GB`（默认 750）是硬性预算。

## 3. 固定模型身份

**一条命令填好并核验全部必填身份字段**
（`KVP_MODEL_REVISION`、`KVP_TOKENIZER_REVISION`、`KVP_CHAT_TEMPLATE_DIGEST`）：

```bash
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/MiMo-V2.6-Pro-MOPD"
```

从磁盘上实际存在的文件（权重索引、分词器文件、按单一文档化算法处理的聊天模板）
派生确定性指纹，直接写入 `configs/mimo-v2.6-pro/identity.env`；脚本最后
核验写入结果（缓存命名空间必须能计算）。无需手动粘贴。如果退出码非零，
说明身份未就绪 —— 请阅读其消息。

已经在追踪上游提交 SHA？先设置它，只派生其余字段：

```bash
export KVP_MODEL_REVISION="$(curl -fsSL https://huggingface.co/api/models/XiaomiMiMo/MiMo-V2.6-Pro-MOPD | python3 -c 'import json,sys; print(json.load(sys.stdin)["sha"])')"
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/MiMo-V2.6-Pro-MOPD"
```

## 4. 安装 LMCache CLI

```bash
python3 -m venv ~/.venvs/lmcache
~/.venvs/lmcache/bin/pip install --upgrade pip
~/.venvs/lmcache/bin/pip install -r "$REPO/requirements-lmcache.txt"
export PATH="$HOME/.venvs/lmcache/bin:$PATH"
```

`PATH` 只在当前终端有效（若需在新终端直接调用 `lmcache`，请重复此 export）。
若 pip wheel 与镜像 ABI 不匹配（导入错误），参见[故障排查](Troubleshooting.zh) ——
备用方案直接从固定的镜像内运行 `lmcache server`。

## 5. 预检

```bash
bash "$REPO/scripts/preflight.sh"
```

出现 `preflight PASSED` 即可继续。每个 `[!!]`（双感叹号）都会给出需要修复的
具体内容。带模型目录运行一次 —— 聊天模板摘要会自动计算：

```bash
KVP_MODEL_DIR="$HOME/models/MiMo-V2.6-Pro-MOPD" bash "$REPO/scripts/preflight.sh"
```

将打印的 `KVP_CHAT_TEMPLATE_DIGEST=…` 行原样复制到 `identity.env`。

## 6. 启动持久缓存服务

```bash
bash "$REPO/scripts/start-cache.sh"
```

服务在后台运行；日志和 pid 位于 `KVP_CACHE_ROOT` 下。此前缓存的数据会被
保留 —— 启动绝不会清空缓存。

## 7. 启动带缓存的 vLLM

```bash
export IMAGE="$(grep -m1 -E '^\s*#?\s*IMAGE=' "$HOME/recipes/recipes/rtx-pro-6000/mimo-v2.6-pro-hotsplit/tp4.env.example" | sed 's/^[^=]*=//; s/#.*//; s/^[[:space:]]*//; s/[[:space:]]*$//; s/"//g')"
export MODEL_DIR="$HOME/models/MiMo-V2.6-Pro-MOPD"
bash "$REPO/scripts/run-vllm-with-persist.sh"
```

启动脚本逐项复制生产配方的参数，并附加 KV 连接器。配方补丁会校验校验和，
以只读方式挂载。

## 8. 验证

```bash
bash "$REPO/scripts/test-recovery.sh"
```

预热 → 重启 vLLM → 重新发送；然后预热 → 重启两个服务 → 重新发送。
脚本将各阶段的 `cached_tokens` 和恢复证据输出到 `benchmarks/results/`。
磁盘恢复的证明是：每次重启后 `cached_tokens > 0` **加上**缓存日志中的
`Retrieved` 行 —— 仅凭速度提升不算证明。

## 下一步

* [配置](Configuration.zh) —— 调参项
* [配方集成](Recipes-Integration.zh) —— 在配方中通过 `KV_PERSIST=1` 开关
* [故障排查](Troubleshooting.zh) —— 出现异常时该做什么