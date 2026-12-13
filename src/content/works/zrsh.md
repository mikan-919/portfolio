---
title: "zrsh"
category: "other"
role: "Concept / Design"
description: "POSIX.1-2024をベースに、普段使いの行編集と罠を防ぐ安全構文を載せたRust製シェル。"
techStack:
    - "rust"
tags:
    - "Shell"
    - "POSIX"
    - "CLI"
github: "https://github.com/mikan-919/zrsh"
githubVisibility: "public"
date: 2026-11-29
isComingSoon: false
---

POSIX.1-2024の仕様をベースにしつつ、対話シェルとしての使い心地と書き間違いへの備えを足していく設計のRust製シェル。
既存のスクリプトを壊さずに動かしながら、手元の普段使いでも困らないところを狙って組んでいる。

対話モードでは端末をrawモードで扱う行エディタ（Emacsモード・POSIX viモード）を持ち、シェル自身のトークナイザで入力中の構文を色分けする。
コマンド・ファイル・変数の補完や、`Ctrl-R`と`fc`による履歴検索、プロセスグループ単位のジョブ制御（`fg` / `bg` / `Ctrl-Z`）まで一通り動く。

シェルスクリプトで踏みやすい罠への対策として、変数をそのまま渡した`echo "$x"`や空配列に対する`[ -n "$arr" ]`を実行前に警告し、パイプライン末尾の`exit`も確認を出すようにした。
例外処理にあたる`{ } catch / always`構文も備えており、`hyperfine`での計測では起動0.93 ms・組み込みループ1.6 msと`dash`に近い速さで動いている。
