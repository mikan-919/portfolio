---
title: "hypharness"
category: "web app"
role: "Concept / Design"
description: "最終目的を課題に分解し、複数のエージェントが分担して解きながら自身を改良するハーネス。"
techStack:
    - "typescript"
    - "bun"
tags:
    - "AI Agent"
    - "Multi Agent"
    - "Self Improvement"
github: "https://github.com/mikan-919/hypharness"
githubVisibility: "public"
date: 2026-10-29
isComingSoon: false
---

利用者との対話で最終目的を詰め、分解役が課題文に分ける。
各課題は方針役が受け入れ条件と「やらないこと」を決め、検証生成役が失敗するテストを書き、回答エージェントが解く。

エージェントは中央のまとめ役を持たず、共有文脈とタスク待ち行列で作業を分担するDeLM方式で動く。
検査を通った解答は統合ブランチに課題ごとのコミットとして積まれる。

課題をまたぐ層では、弱点発見・提案・回帰テスト・採用の周を回してハーネス自身のコードとプロンプトを改良する。
ダッシュボードはirisoutで作った。

2026年11月にこの版の開発を止め、のちにGoでLLM研究向けに組み直した。
止めた理由と次に持っていく設計判断は[hypharnessを止めた](/blog/2026-11-13-hypharness/)およびZennの記事「[複数のエージェントに課題を解かせ、自身も改良するハーネスを10日で止めた](https://zenn.dev/mikan_919/articles/hypharness-retrospective)」、さらに後続環境へ引き継いだ原則を含めてZenn Book「[コードを読まないままAIと開発して踏んだ地雷と、破綻させない外堀の作り方](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code)」に書いた。
