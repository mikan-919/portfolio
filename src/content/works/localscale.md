---
title: "localscale"
category: "other"
role: "Concept / Design"
description: "複数のAIエージェントが同一リポジトリを壊さず並列編集するための、Rust標準ライブラリのみで組んだ統治・MCP基盤。"
techStack:
    - "rust"
tags:
    - "MCP"
    - "AI Agent"
    - "Tailscale"
    - "OAuth"
github: "https://github.com/mikan-919/localscale"
githubVisibility: "public"
date: 2026-12-06
isComingSoon: false
---

複数のAIエージェントや並列サブエージェントが同じワークスペースを安全に同時操作するための、デュアルトランスポート（ローカル`--stdio`＋Tailscale内蔵Streamable HTTP）対応MCPサーバー兼CLI。
外部クレートを一切使わずRustの標準ライブラリ（`std`・`#![forbid(unsafe_code)]`）だけで組んでおり、単一バイナリとしてGitHub Releasesとcrates.ioに`v0.6.0`まで公開した。

HTTP/1.1のKeep-Alive接続とSSEストリーミング、JSONパーサー、JSON-RPC 2.0のバッチ処理、SHA-256、OAuth 2.1（PKCE S256と動的クライアント登録）までを`std`のみで書いている。
起動すると`tailscale funnel`（または`serve`）を子プロセスとして立ち上げ、初回に自動生成したパスフレーズとOAuthトークンを`~/.local/state/localscale/`に保存するため、設定ファイルなしで使い始められ、終了時には公開ルートも自動で閉じる。

並列エージェント群の統治機能として、ディレクトリ・ファイル・同一ファイル内関数単位の階層スコープ排他所有権リース（`claim_scope`）、シンボル単位CASと永続ウォームクリーンルーム検証・故障隔離（`partial_promote`）を備えた原子的トランザクション編集、インプロセスJSサブセットVMによる1往復マルチツール合成（`code_mode`）、9言語対応の中心性ランク付き`LSI1` Repo-MapとEpistemic Push-MTP、単一GPUジョブを直列化するFIFOキュー、デーモン再起動後も生存する永続バックグラウンド実行を備える。
公開範囲を絞るため、シンボリックリンクを辿ってワークスペースの外へ出るアクセスを弾く検査も入れている。
実装の詳細はZennの記事「[外部依存ゼロのRust標準ライブラリだけでOAuth 2.1 + Tailscale内蔵MCPサーバー「Localscale」を作った](https://zenn.dev/mikan_919/articles/localscale-zero-dep-rust-mcp)」に、読み取り専用マウントや永続タスクを用いた境界設計はZenn Book「[コードを読まないままAIと開発して踏んだ地雷と、破綻させない外堀の作り方](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code)」にまとめた。
