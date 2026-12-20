---
title: "botness"
category: "desktop app"
role: "Concept / Design"
description: "Botごとに永続Dockerコンテナと1本のSQLite履歴を持たせて常駐・協調させるエージェント実行基盤。"
techStack:
    - "rust"
    - "typescript"
    - "bun"
tags:
    - "AI Agent"
    - "GPUI"
    - "Docker"
github: "https://github.com/mikan-919/botness"
githubVisibility: "public"
date: 2026-12-02
isComingSoon: false
---

使い捨てのチャットセッションではなく、Botごとに専用の永続Dockerコンテナと1本のSQLiteタイムラインを持たせて常駐・協調させる実行基盤。
ホスト側のデーモン`botnessd`がLLM呼び出し・MCPサーバー・秘密情報（`secrets.env`）を持ち、コンテナ内では静的リンクした`botness-runner`がファイル操作と`bash`だけを受け持つ。

計画だけを練る`plan`モードでは、ランナーの実行ユーザーを書込権限のないUIDへ落としてカーネル側で変更を防ぐ。
編集位置を行番号とハッシュの組で確かめる`fs_edit`や、読み直したファイル・古い長文出力を1行の控えに置き換えて文脈の圧迫を抑えるSupersedeと`condense`を入れた。
自前の実行ループのほか、ACP（Agent Client Protocol）経由でClaude CodeやCodexも動かせる。

手元の操作画面としてTUIとGPUI製のネイティブデスクトップアプリ（Linux / Windows）を用意した。
外出先からも確認できるよう、Cloudflare Workers上のNoiseプロトコル（エンドツーエンド暗号化）リレー越しに承認や指示を送れるスマートフォン向けPWAも組んでいる。
ホスト・コンテナ分離やUID降格などの物理境界設計は、Zenn Book「[コードを読まないままAIと開発して踏んだ地雷と、破綻させない外堀の作り方](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code)」のチャプター09にもまとめている。
