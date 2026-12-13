---
title: "qwenling"
category: "other"
role: "Concept / Design"
description: "Qwen4-35B-A3Bを16 GBのGPU 1枚で動かす、RustとCUDA製の推論エンジン。"
techStack:
    - "rust"
tags:
    - "LLM"
    - "Inference"
    - "CUDA"
github: "https://github.com/mikan-919/qwenling"
githubVisibility: "public"
date: 2026-12-05
isComingSoon: false
---

35BパラメータのMoE言語モデルQwen4-35B-A3Bを、RTX 5060 Ti 16 GB（Blackwell / `sm_120`）1枚で動かす推論エンジン。
Strataの量子化重み（`.strata`）をVRAMに収め、GGUF形式のPLE n-gram埋め込み表はホストメモリからコピーなしで参照する構成にして、crates.ioに`v0.2.0`を公開した。

注意機構にはQSA（Qwen Sparse Attention）を使い、既定で64Kトークン、設定次第で1,048,576（1M）トークンまでの文脈を扱える。
本体のKVキャッシュと選択ブロックを共有して7トークン先を下書きするDFly2投機的デコード（小さな下書き機構で先読みし、本体がまとめて確かめる方法）に対応しており、64K文脈での生成速度は下書きなしで146〜149 tokens/s、DFly2併用時は受容率に応じて175〜236 tokens/sだった。

過去ターンの状態（KV・GDN・PLE）を引き継ぐ対話CLIのほか、外部のHTTPクレートを使わないOpenAI互換サーバーを備える。
サーバーでは関数呼び出し（`tools` / `tool_choice`）、共通プレフィックスの状態を使い回す複数候補生成（`n`）、`logprobs`、`json_object`出力などを動かせる。
