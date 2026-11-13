> [English](Quick-Start) | [Русский](Quick-Start.ru) | **中文**

# 快速开始

一条直线路径：安装 → 配置 → 启动 → 验证。所有命令都可以直接复制执行；
`setup-identity.sh`（步骤 3）会自动填写并核验全部身份字段，不需要手动粘贴
模型版本号。唯一需要提前知道的设置是 `KVP_CACHE_DEVICE`（在步骤 2 中设置，步骤 8 中验证）：
设置它可确保缓存确实落在目标 NVMe 上。不设置时设备会自动探测、同样可以
工作，但若探测不唯一，验证会以 INCONCLUSIVE 收尾而非 PASS。需要保证 PASS
时请在 `cache.env.local` 中设置它；首次运行不受任何阻碍。

所有命令在带 GPU（以及存放缓存的 NVMe）的主机上、以运行 Docker 的用户身份执行。
不在 Docker 内，不在其他机器上。下面的 `REPO` 是克隆目录 —— 命令中明确写出，
无需额外补充。

## 0. 前提条件

* Linux 主机（任意发行版），配备 NVIDIA GPU、Docker、固定的 vLLM 镜像和
  MiMo-V2.6-Pro 本地模型目录。
* 本地 NVMe 可用空间不少于缓存预算（默认 1.5 TB）；实际边界为固定设备上的可用空间。
* `sikkatu/recipes` 的生产配方已在磁盘上（kv-persistence 脚本仅使用其
  `tp4.env.example`（IMAGE 摘要）与 `patches/` + `MANIFEST.sha256`（只读挂载）；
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
`KVP_CACHE_BUDGET_GB`（默认 1500）是硬性预算。
这里还可以设置 `KVP_CACHE_DEVICE` —— 步骤 8 的验证所对照的物理 NVMe
设备名；即使自动探测不唯一，设置它也能保证 PASS 可达。

## 3. 固定模型身份

**一条命令填好并核验全部必填身份字段**
（`KVP_MODEL_REVISION`、`KVP_TOKENIZER_REVISION`、`KVP_CHAT_TEMPLATE_DIGEST`）：

```bash
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/<your-model-dir>"
```

从磁盘上实际存在的文件（权重索引、分词器文件、按单一文档化算法处理的聊天模板）
派生确定性指纹，直接写入 `configs/mimo-v2.6-pro/identity.env`；脚本最后
核验写入结果（缓存命名空间必须能计算）。无需手动粘贴。如果退出码非零，
说明身份未就绪 —— 请阅读其消息。

已经在追踪上游提交 SHA？先设置它，只派生其余字段：

```bash
export KVP_MODEL_REVISION="$(curl -fsSL https://huggingface.co/api/models/XiaomiMiMo/MiMo-V2.6-Pro-MOPD | python3 -c 'import json,sys; print(json.load(sys.stdin)["sha"])')"
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/<your-model-dir>"
```

## 4. 安装 LMCache CLI

```bash
python3 -m venv ~/.venvs/lmcache
~/.venvs/lmcache/bin/pip install --upgrade pip
~/.venvs/lmcache/bin/pip install -r "$REPO/requirements-lmcache.txt"
```

创建 venv 需要 **Python 3.12 或更新版本**——已验证的主机运行在 **3.13.15**
（生产镜像自带 3.12；`requirements-lmcache.txt` 两者皆可）。Debian/Ubuntu（已在
Debian 12 测试）系统 Python 是 3.11：请安装更新的解释器（bookworm-backports 或
pyenv），并用 `python3.13 -m venv ~/.venvs/lmcache`（或 `python3.12`）创建 venv。
`python3-venv` 在 Debian 上需单独安装。

不再需要手动 `export PATH=...`（第 49 轮）：kv-persistence 脚本会自行解析
`~/.venvs/lmcache/bin` 并加入 PATH。新终端中无需重复任何内容——IMAGE 和
MODEL_DIR 自动解析（第 48 轮）。若 pip wheel 与生产镜像 ABI 不匹配（导入
错误），参见 [Troubleshooting](Troubleshooting.zh)——备用方案直接从固定的
镜像运行 `lmcache server`。

## 5. 预检

```bash
bash "$REPO/scripts/preflight.sh"
```

出现 `preflight PASSED` 即可继续。每个 `[!!]`（双感叹号）都会给出需要修复的
具体内容。带模型目录运行一次 —— 聊天模板摘要会自动计算：

```bash
KVP_MODEL_DIR="$HOME/models/<your-model-dir>" bash "$REPO/scripts/preflight.sh"
```

此处不需要手动复制：`setup-identity.sh`（步骤 3）已写入 digest；
上面的命令只是确认它与模型目录一致。

## 6. 启动后台服务（监控 + 缓存）

```bash
bash "$REPO/scripts/start-observability.sh"   # Grafana -> http://localhost:3000（匿名 Admin）
bash "$REPO/scripts/start-cache.sh"           # 持久缓存服务
```

或者直接在第 7 步执行一次 `start-all.sh` —— 它会自动启动这两个服务（已运行则跳过）。

与 LMCache 仪表盘一起，同一次启动还会部署推理仪表盘
**kv-persistence · Inference (vLLM + GPU)**——见 Grafana →
Dashboards → 文件夹 `kv-persistence`。GPU 面板需要 GPU exporter
（检测到时自动启用——见 `KVP_OBS_GPU`）。

监控栈必须先启动：缓存会自动检测 OTel 收集器并推送指标——无需
`USE_OBSERVABILITY` 标志。所有栈端口仅绑定 `127.0.0.1`。

缓存服务以分离方式运行（`setsid nohup`），断开 SSH 或关闭终端不受影响；日志和
pid 位于 `KVP_CACHE_ROOT` 下。此前缓存的数据会被保留——启动绝不会清空缓存。

### 无损压缩（自第 48 轮起为默认）

块默认以无损 zstd 存储（真实 KV 负载上约 1.1–1.4x 更小）。使用其他编解码器：

```bash
LMCACHE_L2_SERDE=lz4 bash "$REPO/scripts/start-cache.sh"   # lz4
LMCACHE_L2_SERDE=none bash "$REPO/scripts/start-cache.sh"  # 字节精确 raw
```

`zstd` 仅需 `zstandard` 包，`lz4` 仅需 `lz4`；启动前的检查要求确切的所选
编解码器。每个帧都带 CRC32：损坏会被检测并按 cache miss 处理，绝不会作为错误
KV 返回。编解码器属于缓存身份命名空间：切换编解码器会使已存储块变成安全的
MISS。

## 7. 启动带缓存的 vLLM

此步骤的前置条件：

1. **生产配方必须在磁盘上**，位于启动器默认期望的路径（或用 `RECIPE_DIR`
   指向它）：
   ```bash
   git clone https://github.com/sikkatu/recipes.git ~/sikkatu-recipes
   ```
   启动器仅读 `tp4.env.example` 以复用配方固定的 `IMAGE` 摘要及经校验和验证的
   `patches/`（以只读挂载）；配方本身绝不被修改。
2. **`API_KEY` 自动生成。** 在默认回环地址（`BIND=127.0.0.1`）上，启动器
   首次运行时生成密钥并保存到规范路径 `$HOME/.config/kvp/api_key`
   （mode 600；`live/api_key` 是镜像）——无需手动操作。
   **非回环**地址必须显式设置密钥：
   ```bash
   export API_KEY="$(openssl rand -hex 24)"    # 记下来
   ```
3. `MODEL_DIR` —— 通常无需设置。不设置时启动脚本会自动定位模型：
   身份固定值（`identity.env.local` 中手工写入的 `KVP_MODEL_DIR=`，若你
   自己写过——`setup-identity.sh` 不会添加此行）或 `~/models` 下唯一的
   模型目录。`live/model_dir` 记住启动时**最近一次**使用的模型
   目录，并在下次启动时优先尝试。若模型位于其他位置，或 `~/models` 下有
   多个模型目录，请显式设置 `MODEL_DIR`；它必须与步骤 3 推导身份时用的
   目录一致。注意：`setup-identity.sh`（步骤 3）只核验身份——它不创建、
   也不移动任何模型目录。

```bash
cd "$REPO"
bash "$REPO/scripts/start-all.sh"
```
这就是全部命令（第 48 轮）——无需 export 和任何标志。启动器自动解析一切：
* **IMAGE** —— 从配方的 `tp4.env.example` 摘要读取（然后记入 `live/image`）；
* **MODEL_DIR** —— 依次从 `live/model_dir`（**最近一次**启动使用的模型
  目录——每次成功解析模型都会重写该文件，因此实验性的 `export MODEL_DIR=...`
  会成为下次启动的记忆选项）、身份固定值（`identity.env.local` 中手工写入
  的 `KVP_MODEL_DIR=`）或 `~/models` 下唯一的模型目录读取；
* **same-UID** 是默认模式——引擎容器以您的 `uid:gid` 运行，全程无需 root
  （如需 root：`KVP_SAME_UID=0`）；
* 编解码器默认 **lossless zstd**——不再需要 `USE_LOSSLESS_SERDE`
  （如需字节精确 raw：`USE_LOSSLESS_SERDE=0`）。
若第 6 步用了 `sudo`，这里也用 `sudo`（模式 B）；否则两个服务都以您的用户
运行（模式 A）。两个进程在 CUDA IPC 边界必须看到相同的 UID。
`KVP_SAME_UID=1`（默认）以您的 uid:gid 运行引擎容器——全程无需 root；
缓存服务也以同一用户运行。若第 6 步用了 `sudo`，这里也用 `sudo` 并去掉
`KVP_SAME_UID`（root 模式）。两个进程在 CUDA IPC 边界必须看到相同的 UID。若第 6 步用了 `USE_LOSSLESS_SERDE=1`，请在此传入相同的开关（它
属于缓存身份的一部分）；自第 46 轮起，启动器将有效编解码器记录到
`$KVP_CACHE_ROOT/engine-identity.env`，因此 `verify-engine-identity.sh` 与
`test-recovery.sh`（第 8 步）在新终端中无需重复该开关。

引擎就是生产配方（`run-tp4-hotsplit.sh`，带 `KV_PERSIST=1`）：KV 连接器、
缓存身份命名空间挂载、`--enable-prompt-tokens-details` 和固定的 `--block-size`
都来自它的 `KV_PERSIST=1` 分支（见[配方集成](Recipes-Integration.zh)）。
配方补丁会校验校验和，以只读方式挂载。

## 8. 验证

```bash
bash "$REPO/scripts/verify-engine-identity.sh"   # 必需门禁：引擎配置 == identity 固定值
bash "$REPO/scripts/test-recovery.sh"            # 验收：PASS / INCONCLUSIVE / FAIL (exit 0/5/1)
```

`test-recovery.sh` 在接触缓存**之前**先调用 `verify-engine-identity.sh`：如果任一 identity
固定值与运行中引擎不符，拒绝复用缓存（exit 4）。如果无法验证某个值（例如 `KVP_MODEL_DIR`
未设置），结果为 **INCONCLUSIVE**（exit 5）——绝不悄悄 PASS。物理 NVMe 检查通过
`KVP_CACHE_DEVICE` 进行；在 `cache.env.local` 中设置它后 PASS 才可达。

预热 → 重启 vLLM → 重新发送；预热 → 重启两个服务 → 重新发送。脚本按阶段输出
`cached_tokens` 和恢复证据到 `benchmarks/results/`。磁盘恢复的证明是每次重启后
`cached_tokens > 0` 加上缓存日志中的 L2/磁盘读取事件，并有物理 NVMe 读取计数器佐证 ——
单凭速度绝不作为证据。

## 下一步

* [配置](Configuration.zh) —— 调参项
* [配方集成](Recipes-Integration.zh) —— 在配方中通过 `KV_PERSIST=1` 开关
* [故障排查](Troubleshooting.zh) —— 出现异常时该做什么