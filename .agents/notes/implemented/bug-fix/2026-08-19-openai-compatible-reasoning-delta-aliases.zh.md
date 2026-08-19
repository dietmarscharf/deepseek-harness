# Agent Note: 接受 OpenAI 兼容后端的 reasoning 增量别名

Status: implemented

[English](2026-08-19-openai-compatible-reasoning-delta-aliases.md) | 中文

## 问题

`llm-deepseek/src/translate.ts` 仅在收到 `delta.reasoning_content` 时打开思考块。OpenAI 兼容后端对思考增量字段的命名并不一致：vLLM ≥ 0.27 发送 `reasoning`（上游改名见 vllm-project/vllm#27755），部分网关发送 `reasoning_text`。指向此类后端时，翻译器会静默丢弃全部思考增量：重推理模型在首个可见文本之前流式输出数分钟的"沉默"，纯思考轮次被判定为空补全，`EMPTY_RESPONSE` 重试策略进而对缓慢的本地后端形成重试风暴。生产环境（vLLM 0.27.1 + NVIDIA-Nemotron-3.5-Lightning-30B-A3B，`--reasoning-parser nemotron_v3`，OpenAI 兼容网关）实测复现；discussion #199 亦独立报告了 vLLM 0.25.2 下的同一问题。

## 决定

在打开与扩展思考块时，将 `reasoning` 与 `reasoning_text` 作为 `reasoning_content` 之后的回退字段读取。空首块规则保持不变，并适用于实际承载增量的任一别名。`WireDelta` 记录这两个别名，使线格式类型与翻译器的实际接受范围保持一致。

## 备选方案

**改在网关侧归一化。** 作为通用修复被否决：它只修复单个部署，而所有自托管 vLLM ≥ 0.27 用户都会遇到同样的沉默；内置的 pi-ai 路径早已接受全部三个别名，原生适配器不应落后。

**仅别名 `reasoning`。** 被否决：暴露 `reasoning_text` 的网关部署（见 discussions #231/#1780 中的 `reasoning_text` 回传报告）仍会沉默；同时接受两者才能闭合该字段族。

## 后果

OpenAI 兼容后端的思考增量与 DeepSeek 自身线格式完全一致地以思考块流式呈现；纯思考轮次不再被判空。新增一条 translate spec 以 vLLM 字段名为输入，镜像既有的 `reasoning_content` 用例。对 DeepSeek API 本身无行为变化：`reasoning_content` 保持优先。
