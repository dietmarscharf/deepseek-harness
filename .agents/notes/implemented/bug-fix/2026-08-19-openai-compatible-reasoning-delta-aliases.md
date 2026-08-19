# Agent Note: Accept OpenAI-compatible reasoning delta aliases

Status: implemented

English | [中文](2026-08-19-openai-compatible-reasoning-delta-aliases.zh.md)

## Problem

`llm-deepseek/src/translate.ts` opened reasoning blocks only for `delta.reasoning_content`. OpenAI-compatible backends name the thinking delta differently: vLLM ≥ 0.27 emits `reasoning` (the upstream rename tracked in vllm-project/vllm#27755), and some gateways emit `reasoning_text`. Pointed at such a backend, the translator dropped every thinking delta: reasoning-heavy models streamed minutes of apparent silence before the first visible text, and reasoning-only turns surfaced as empty completions, which the `EMPTY_RESPONSE` retry policy escalated into retry storms against slow local backends. Observed in production against vLLM 0.27.1 serving NVIDIA-Nemotron-3.5-Lightning-30B-A3B (`--reasoning-parser nemotron_v3`) behind an OpenAI-compatible gateway; independently reported for vLLM 0.25.2 in discussion #199.

## Decision

Read `reasoning` and `reasoning_text` as fallbacks after `reasoning_content` when opening and extending reasoning blocks. The empty-first-chunk rule is unchanged and applies to whichever alias carries the delta. `WireDelta` documents the two aliases so the wire types stay honest about what the translator accepts.

## Alternatives considered

**Normalize at the gateway instead.** Rejected as the general fix: it repairs one deployment, while every self-hosted vLLM ≥ 0.27 user hits the same silence; the bundled pi-ai path already accepts all three aliases, so the native adapter was strictly behind.

**Alias only `reasoning`.** Rejected because gateway deployments that surface `reasoning_text` (see the `reasoning_text` pass-back reports in discussions #231/#1780) would remain silent; accepting both closes the family.

## Consequences

Thinking deltas from OpenAI-compatible backends stream as reasoning blocks exactly like DeepSeek's own wire format; reasoning-only turns no longer classify as empty. A new translate spec exercises the vLLM field name, mirroring the existing `reasoning_content` spec. No behavior change for the DeepSeek API itself: `reasoning_content` keeps precedence.
