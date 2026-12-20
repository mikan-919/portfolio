---
title: "seark"
category: "other"
role: "Concept / Design"
description: "メモリマップした単一パック上で1-bit量子化ベクトルとBM25を統合検索する、ローカル完結の検索・MCPエンジン。"
techStack:
    - "rust"
tags:
    - "Search"
    - "MCP"
    - "Formal Verification"
github: "https://github.com/mikan-919/seark"
githubVisibility: "public"
date: 2026-12-20
isComingSoon: false
---

外部の検索スクレイピングに頼らず、手元にメモリマップした単一の`.srk`パック上で疎密ハイブリッド検索とAIエージェント向けのMCP Groundingを提供するローカル検索エンジン。
コア層（`seark-core`）は外部クレートなし・`#![forbid(unsafe_code)]`のRust 2024で書き、Kaniモデル検査器でバイナリ境界やセッション許可リストの不変条件を検証している。

検索パイプラインにはRaBitQ 1-bit量子化ベクトル・SQ4再スコア・Block-Max WANDによるBM25・識別子向けの2段転置インデックスを組み合わせた。
公式Rust `std`ドキュメント（約6.3万チャンク、35.6 MiB）に対してコールドマウント約0.04 ms、検索レイテンシ中央値3.9 msで動作する。

配布面ではEd25519（Minisign）署名付きのカタログリポジトリ`seark-registry`と、40文字コミットハッシュおよびBLAKE3ダイジェストで固定したHugging Face Dataset上のパック配布を直結し、Pure-Rust TLS（`rustls`）のみで検証付き同期が完結するようにした。
