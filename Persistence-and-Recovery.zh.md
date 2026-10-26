> [English](Persistence-and-Recovery) | [Русский](Persistence-and-Recovery.ru) | **中文**

# 持久化与恢复

项目验收标准：重启后，同一会话必须复用从 NVMe 恢复的 KV 块 —— 明显更快，
且以磁盘证据证明，而非仅凭速度。

## 证据清单

同一提示词每次重启后，必须满足以下全部条件：

1. 响应中 `usage.prompt_tokens_details.cached_tokens > 0`
   （引擎复用了已计算的 prefill 结果）。
2. 重启后 `KVP_CACHE_ROOT/lmcache-server.log` 出现 `Retrieved` 行
   （缓存确实在从存储中提供数据）。
3. L2 字节数没有因重建同样数据而增长
   （前后各执行一次 `bash scripts/budget-report.sh status`）。
4. TTFT/prefill 相比可比的冷启动基线下降。
5. 回答文本依然正确（抽查）。

仅凭速度提升不满足验收里程碑。

## 场景 A —— 重启 vLLM，缓存服务保持运行

```bash
bash scripts/test-recovery.sh
```

脚本用长提示词预热缓存，重启 vLLM 容器，然后重新发送完全相同的请求。
各阶段摘要写入 `benchmarks/results/<UTC-ts>-recovery/`。

手动等价操作：

```bash
# 预热
bash scripts/benchmark.sh cold 3000
# 仅重启 vLLM，等待 API 恢复应答
docker restart mimo-pro-tp4-kvp
until curl -fsS --max-time 3 -H "Authorization: Bearer $(head -n1 live/api_key | tr -d '[:space:]')" http://127.0.0.1:30007/v1/models >/dev/null 2>&1; do sleep 10; done
bash scripts/benchmark.sh after-vllm-restart 3000     # cached_tokens 必须 > 0
```

## 场景 B —— 两个服务都重启，NVMe 数据保留

`test-recovery.sh` 接着执行 `stop-cache.sh` → `start-cache.sh` →
`docker restart` → 同一请求。此时缓存服务和 vLLM 都从零启动：
恢复证明了 `nixl_store_dynamic` 文档化的磁盘索引惰性重建。恢复/查找
耗时从缓存日志中记录。

## 冷 / 热 / 已恢复 —— 如何区分

| 观察 | 含义 |
|---|---|
| `cached_tokens` = 0 | 冷（无复用） |
| 有 `Retrieved` 行，TTFT 小 | 热（L1 命中） |
| 重启*后*有 `Retrieved` 行，TTFT 小于冷启动 | 从 NVMe 恢复（我们要的正是这个） |

## 什么会使缓存失效（按设计）

改变任何身份字段 —— 模型版本、分词器、KV 类型、块布局、TP 大小、聊天模板 ——
会让部署进入新命名空间：旧数据不再被寻址。这是隔离，不是删除。
恢复原配置即可继续复用旧数据。

## 重复测试

`scripts/test-recovery.sh` 每次运行都新建结果目录；不覆盖任何内容。
引用数值取每种配置 ≥3 次重复的中位数（见基准测试页）。