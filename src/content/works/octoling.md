---
title: "octoling"
category: "other"
role: "Concept / Design"
description: "Inkling-2 Miniの文章部分を16 GBのGPU 1枚で動かす、RustとCUDA製の推論エンジン。"
techStack:
    - "rust"
tags:
    - "LLM"
    - "Inference"
    - "CUDA"
github: "https://github.com/mikan-919/octoling"
githubVisibility: "public"
date: 2026-11-21
isComingSoon: false
---

Thinking Machines Labの言語モデルInkling-2 Miniの文章部分を、RTX 5060 Ti 16 GB 1枚で動かす推論エンジン。
OpenAI互換のHTTP API、ターミナルでの1回の質問、速さの測定の3つの使い方がある。

重みは公式のsafetensorsと、Strataが配布する量子化済みのSQ-10を読む。
SQ-10では全体がVRAMに入り、投機的デコード（小さな下書きモデルが数トークン先を予想し、本体がまとめて確かめる方法）で生成する。
下書きモデルDFlash2を使うと、4つの入力で114〜206 tokens/sだった。
長い文脈ではKVキャッシュをFP8で持ち、131,072トークンの文脈が16 GBに入る。

速さはStrataと同じGPU・同じ重みで交互に測って比べた。
速くした変更を測り直して戻した経緯は[16 GBのGPU 1枚でInkling-2 Miniを動かす推論エンジンを、測りながら速くした](/blog/2026-11-27-octoling/)に書いた。
その後も複数のリクエストを並行してさばく連続バッチやOpenAI互換のペナルティ・`logit_bias`などを足し、crates.ioに`v0.3.2`まで公開している。
