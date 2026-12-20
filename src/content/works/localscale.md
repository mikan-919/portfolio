---
title: "localscale"
category: "other"
role: "Concept / Design"
description: "ローカルの作業領域をクラウド上のAIエージェントへ公開する、Rustの標準ライブラリだけで組んだStreamable HTTP MCPサーバー。"
techStack:
    - "rust"
tags:
    - "MCP"
    - "Tailscale"
    - "OAuth"
github: "https://github.com/mikan-919/localscale"
githubVisibility: "public"
date: 2026-12-06
isComingSoon: false
---

手元のワークスペースをGeminiなどのクラウド上のAIエージェントから触れるようにするための、Streamable HTTP方式のMCPサーバー。
外部クレートを使わずRustの標準ライブラリ（`std`・`#![forbid(unsafe_code)]`）だけで組んでおり、単一バイナリとしてcrates.ioに`v0.5.0`を公開した。

HTTP/1.1のKeep-Alive接続とSSEストリーミング、JSONパーサー、JSON-RPC 2.0のバッチ処理、SHA-256、OAuth 2.1（PKCE S256と動的クライアント登録）までを`std`のみで書いている。
起動すると`tailscale funnel`（または`serve`）を子プロセスとして立ち上げ、初回に自動生成したパスフレーズとOAuthトークンを`~/.local/state/localscale/`に保存するため、設定ファイルなしで使い始められ、終了時には公開ルートも自動で閉じる。

エージェント向けの機能として、シンボル単位のCASとクリーンルーム検証を備えた原子的トランザクション編集、中心性ランク付きRepo-Map抽出、並列サブエージェント向けの階層スコープ所有権リース、単一GPUジョブを直列化するFIFOキュー、デーモン再起動後も生存する永続バックグラウンド実行を備える。
公開範囲を絞るため、シンボリックリンクを辿ってワークスペースの外へ出るアクセスを弾く検査も入れている。
実装の詳細はZennの記事「[外部依存ゼロのRust標準ライブラリだけでOAuth 2.1 + Tailscale内蔵MCPサーバー「Localscale」を作った](https://zenn.dev/mikan_919/articles/localscale-zero-dep-rust-mcp)」に、読み取り専用マウントや永続タスクを用いた境界設計はZenn Book「[コードを読まないままAIと開発して踏んだ地雷と、破綻させない外堀の作り方](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code)」にまとめた。
