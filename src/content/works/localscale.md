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
外部クレートを使わずRustの標準ライブラリ（`std`）だけで組んでおり、単一バイナリとしてcrates.ioに`v0.4.0`を公開した。

HTTP/1.1のKeep-Alive接続、JSONパーサー、JSON-RPC 2.0のバッチ処理、SHA-256、OAuth 2.1（PKCE S256と動的クライアント登録）までを`std`のみで書いている。
起動すると`tailscale funnel`（または`serve`）を子プロセスとして立ち上げ、初回に自動生成したパスフレーズとOAuthトークンを`~/.local/state/localscale/`に保存するため、設定ファイルなしで使い始められ、終了時には公開ルートも自動で閉じる。

エージェント向けのツールとして、ファイルの読み書きや複数箇所の同時編集・移動、`ripgrep`と連携した横断検索、タイムアウトやバックグラウンド実行に対応したコマンド実行を備える。
公開範囲を絞るため、シンボリックリンクを辿ってワークスペースの外へ出るアクセスを弾く検査も入れている。
