---
title: "RTX 5060 Ti 16 GB単機でLFM3-1.7BとQwen4-35B-A3Bを完全O(1)定数メモリ化した"
description: "ハイブリッドLLMに少数だけ残されたO(T)のAttention層を、16 GB GPU 1枚での層単位・カスケード蒸留によって定数メモリ機構MES-KVへ置き換え、LFM3-1.7B-MES-KVおよびQwen4-35B-A3B-MES-KV（qwenling v0.4.0）として公開した。"
summary: "LFM3-1.7Bの6層とQwen4-35B-A3Bの10層をMES-KVへ後付け置換し、品質劣化ゼロのまま単一16 GB GPUでの完全O(1)定数メモリ推論（Qwen4で1M文脈対応）を実現した。"
tags: ["LLM", "CUDA", "Rust", "Architecture", "個人開発"]
date: 2026-12-20
---

手元の **RTX 5060 Ti 16 GB** 1枚だけを使い、既存のオープンウェイト言語モデル2機種を文脈長に対してKVメモリが増えない完全な定数メモリ（`O(1)`）モデルへ後付け変換して公開した。

- **[LFM3-1.7B-MES-KV](https://huggingface.co/mikan-919/LFM3-1.7B-MES-KV)**: `LiquidAI/LFM3-1.7B`（全24層）のうち唯一`O(T)`でKVが増える6層のFull-Attentionを定数メモリ化したモデル（`transformers`および[galois](https://github.com/mikan-919/galois)の`galois lfm`サーバーに対応）
- **[Qwen4-35B-A3B-MES-KV](https://huggingface.co/mikan-919/Qwen4-35B-A3B-MES-KV)**: `Qwen4-35B-A3B`（全40層）に残る10層のQSAを10.80 MiBの共通サイドカー重みで定数メモリ化するアダプタ（[qwenling v0.4.0](https://github.com/mikan-919/qwenling/releases/tag/v0.4.0)で単一16 GB GPU上の1M文脈サービングに対応）

## 残された数層だけを挿げ替えるアプローチ

近年のハイブリッドLLMは、`LFM3-1.7B`なら24層中18層（畳み込み13層＋短窓SWA 5層）、`Qwen4-35B-A3B`なら40層中30層（Gated DeltaNet）が最初から定数メモリで動いている。それにもかかわらず、残された6〜10層のGlobal Attentionだけが長文で3 GiB〜20 GiBのKVキャッシュを食うため、16 GBのGPUでは長文脈で破綻していた。

そこで既に`O(1)`の層とFFN / MoE重みはすべて凍結し、残存するGlobal Attention層だけを[MES-KV](https://doi.org/10.5281/zenodo.25060605)（直近の厳密循環リング＋重要度で入れ替える固定長エピソード記憶スロットバンク＋単一Softmax Union-LSE結合）へ置き換えた。蒸留にはクローズド商用LLMの合成データを一切使わず、公開オープンコーパスとローカルTeacher自身の順伝播出力のみを[RC-Muon](https://doi.org/10.5281/zenodo.25423793)で最適化しており、数理定式化と実験詳細は[テクニカルレポート（Zenodo）](https://doi.org/10.5281/zenodo.25472883)として公開している。

## 計測結果の要点

- **LFM3-1.7B-MES-KV**: 全24層の状態サイズが75.43 MiB（HF）/ 90.13 MiB（Galois）・実測Live VRAM 4,626.6 MiBで完全一定（増加量`0.0 MiB`、256K文脈比`34.11倍`削減）になり、Held-Out PPL（2K / 8K）・GSM8K・IFEval・日英Tool-Call・4K Passkeyの全5軸で非劣化（PPLおよびIFEvalは微改善）を確認した。
- **Qwen4-35B-A3B-MES-KV (`qwenling v0.4.0`)**: 10.80 MiBの非回転BF16サイドカーによりKV状態が180.6 MiB（1024-slot、総VRAM 11.85 GB一定）または396.6 MiB（4096-slot、総VRAM 12.07 GB一定）へ収まり、1M文脈比でKVを`99.1%`削減した。2,304トークン未満では元のモデルと100% bit-exact同一の出力を保ちつつ、8K / 16K PPLの改善と`DFly2`投機的デコードの高速化（12K長文で`103.5 → 113.1 tok/s`, `+9.3%`）を確認している。
