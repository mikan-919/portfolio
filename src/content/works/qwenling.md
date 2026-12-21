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
Strataの量子化重み（`.strata`）をVRAMに収め、GGUF形式のPLE n-gram埋め込み表はホストメモリからコピーなしで参照する構成にして、GitHub Releasesとcrates.ioに`v0.4.0`まで公開した。

注意機構には既定のQSA（Qwen Sparse Attention）に加え、`v0.4.0`で全10層のQSAを固定容量のスロットバンクへ置き換える定数メモリモード（`--kv mes`）と、10.80 MiBの共通サイドカー重み[Qwen4-35B-A3B-MES-KV](https://huggingface.co/mikan-919/Qwen4-35B-A3B-MES-KV)（[テクニカルレポート](https://doi.org/10.5281/zenodo.25472883)）を追加した。
もともと定数状態の30層Gated DeltaNetを凍結したまま残る10層のKVキャッシュを180.6〜396.6 MiB一定（1M文脈比99.1%削減）へ抑えることで、16 GB GPU 1枚での1Mトークン文脈サービングに対応している。
本体のKV状態と選択ブロックを共有して7トークン先を下書きするDFly2投機的デコード併用時は、短文（2,304トークン未満）で元のモデルと100%同一の出力を保ちつつ約200 tokens/s、12K長文でも約113 tokens/s（通常QSA比+9.3%）で生成できる。

過去ターンの状態（KV・GDN・PLE）を1回のDMA転送で退避・再利用する対話CLIと単一バイナリ内蔵のWebチャットUIのほか、外部のHTTPクレートを使わないOpenAI互換サーバーを備える。
サーバーでは関数呼び出し（`tools` / `tool_choice`）、`json_schema`による厳密なStructured Outputs、共通プレフィックスの状態を使い回す複数候補生成（`n`）、`logprobs`などを動かせる。
Blackwellで踏んだPDL定数キャッシュ巻き上げバグの解析はZennの記事「[RTX 5060 TiでQwen4-35B-A3Bを動かす推論エンジン「Qwenling」とBlackwell PDLキャッシュ破損バグ](https://zenn.dev/mikan_919/articles/qwenling-sm120-pdl-constant-cache)」にまとめている。
