> [English](Recipes-Integration) | [Русский](Recipes-Integration.ru) | **中文**

# 配方集成

`sikkatu/recipes` 的生产启动脚本带有一个**可选**开关，可以在不改动配方
其他任何内容的情况下接入持久缓存。

## 工作原理

启动脚本（`recipes/rtx-pro-6000/mimo-v2.6-pro-hotsplit` 下的
`scripts/run-tp4-uva.sh`、`scripts/run-tp4-hotsplit.sh`）包含一个小代码块：

```bash
KV_PERSIST="${KV_PERSIST:-0}"
if [ "$KV_PERSIST" = "1" ]; then
  ... 构造 --kv-transfer-config ...
  MODEL_ARGS+=(--kv-transfer-config "$KV_TRANSFER_CONFIG")
fi
```

* **默认关闭** —— 未设置 `KV_PERSIST` 或其为 `0` 时，配方行为与之前
  逐字节一致：无连接器、无新参数。
* **开启**（`KV_PERSIST=1`）—— 启动脚本仅追加 `--kv-transfer-config`，将 vLLM
  指向缓存服务（通过 `kv_connector_module_path` 使用 `LMCacheMPConnector`），
  其余所有参数与普通启动相同。
* 嵌入 JSON 配置前会校验 `KV_PERSIST_HOST` / `KV_PERSIST_PORT`
  （默认 `127.0.0.1:5555`）。

旋钮已记录在 `tp4.env.example` / `.ru` / `.zh` 中（三种语言的变量名、
值与顺序完全一致）。

## 完整启用步骤

1. 按[快速开始](Quick-Start.zh)第 1–6 步安装并启动缓存服务。
2. 在配方的 `tp4.env` 中加入：


```bash
KV_PERSIST=1
```

3. 完全照常启动配方：

```bash
bash scripts/run-tp4-uva.sh
```

当代码块生效时，启动脚本会打印 `KV_PERSIST=1: attaching LMCache connector …` ——
这一行就是缓存已接入的确认信号。

## 禁用 / 回滚

删除 `KV_PERSIST=1` 行（或设为 `0`）并重新启动。这就是全部回滚操作：
配方按设计不被修改，禁用期间 NVMe 上的缓存数据只是被忽略。

## 启动顺序

缓存服务必须在启动脚本接入**之前**运行。顺序：先 `start-cache.sh`，
后配方启动脚本。如果 vLLM 启动时服务不可用，请去掉 `KV_PERSIST=1` 使用
普通配方（或启动缓存后重新拉起）——不要让 vLLM 反复连接失效的连接器
挂在生产环境。

## 选择哪个启动脚本

| 启动脚本 | 场景 |
|---|---|
| `run-tp4-uva.sh` | UVA 基线（已验证可用的配方路径） |
| `run-tp4-hotsplit.sh` | 热/冷专家拆分（动态/静态模式） |

两者接受相同的三个旋钮。用你今天一直在跑的那个即可。

## 配方中*不*包含什么

缓存服务本体、容量策略、身份固定和管理工具都在
[kv-persistence](https://github.com/sikkatu/kv-persistence) 中；
其 wiki 是配置与验证的权威来源。