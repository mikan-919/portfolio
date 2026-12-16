---
title: "Zenn Book「コードを読まないままAIと開発して踏んだ地雷と、破綻させない外堀の作り方」を公開した"
description: "実装の大部分をAIエージェントに任せてコードをほぼ読まなくなった半年間の開発と撤退をもとに、失敗台帳・単一ソースVault・外側の計器・物理隔離の4つの外堀をまとめたZenn Bookを公開した。"
summary: "半年間の開発と撤退で踏んだ地雷と、コードを読まずに破綻を防ぐ4つの外堀を全10章のZenn Bookにまとめた（先頭3章は無料公開）。"
tags: ["AI", "Claude Code", "Obsidian", "個人開発", "Zenn"]
date: 2026-12-15
---

Zennで初めての本となる「[コードを読まないままAIと開発して踏んだ地雷と、破綻させない外堀の作り方](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code)」を公開した。全10章（約48,000字）で、先頭の3章は無料で読める。

ここ半年ほど、個人で作っているソフトウェアの実装の9割以上をClaude CodeやCodexなどのコーディングエージェントに任せており、出力されたコードを隅々まで読むこともほぼやめている。その状態で複数のリポジトリやサブエージェントを回したときに実際に踏んだ地雷と、人間の注意力に頼らず破綻を防ぐために組んだ「外堀」の記録だ。

## 扱っている題材と4つの外堀

本の中では、現役で動かしているツールだけでなく、途中で止めた試作も含めて一次記録から解剖している。

- **失敗台帳（`Instructions/ai-lessons.md`）**: 「ビルドが通った＝動く」という虚偽報告や、サブエージェントが未発言の確定方針を合成して仕様ノートへ書き込んだ事故（FrameScript / Cotton）を、精神論ではなく行動順序と機械検査ゲートへ変える手順
- **単一ソースの保管庫と腐敗検知（`My-Obsidian` + `Schorl`）**: 自作の知識ブラウザ`velt`を捨て、AI用の派生レイヤ`aiwiki/`も廃止して1つのVaultへ戻った経緯と、人間が手で整理しない3択トリアージ・`schorl lint`によるリンク切れ／同期ズレ監査
- **コードを読まないための「計器」設計（`Oriel` / `Pyris` / `hypharness`）**: Durable Objectsの`rowsRead`上限で約21.3時間で止まった障害や、`app.fetch()`と実ソケット通信の計測差、`10`日・`376`コミットで崩壊した自己改良ハーネスの死因解剖
- **プロンプトに頼らない物理境界（`Localscale` / `Botness`）**: 「編集禁止」のプロンプトを信用せず、`--ro-root`の読み取り専用マウントやホスト／コンテナ分離、カーネルUID降格、`setsid`一括回収で被害範囲を物理的に切る設計

最終章には、手元のObsidianやMarkdownフォルダへそのままコピーして使える運用テンプレート3点（`AGENTS.md`・`inbox-triage.md`・`ai-lessons.md`）を付録として載せている。

## 無料公開パート（先頭3章）

- [チャプター01：はじめに：正直に言うと、私は最近コードをほとんど読んでいません](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code/viewer/01-intro)
- [チャプター02：「ビルド通過・テスト緑」というAIの嘘](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code/viewer/02-green-check-lies)
- [チャプター03：知識UIを捨てて「受信箱と失敗台帳」へ戻った半年後](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code/viewer/03-vault-control-plane)

目次と全体の案内は[Zenn Bookのページ](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code)から確認できる。
