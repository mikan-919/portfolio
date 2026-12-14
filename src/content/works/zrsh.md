---
title: "zrsh"
category: "other"
role: "Concept / Design"
description: "POSIX.1-2024をベースに、普段使いの行編集と安全構文、最小限の拡張点を外部クレートなしのRustで組んだシェル。"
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

外部クレートを使わずRustの標準ライブラリ（`std`）だけで組んだ、POSIX.1-2024（Issue 8）準拠のシェル。
既存のPOSIXスクリプトを壊さずに動かしながら、普段使いの対話環境と書き間違いへの備えを単一バイナリに収めており、crates.ioとGitHub Releasesに`v0.1.1`を公開している。

独自構文はすべてPOSIXでは構文エラーになる位置にだけ置いており、`{ } catch / always`による構造化エラー処理、`*.rs(recursive & file; sort -age; take 5)`のように語彙で読めるグロブ修飾子、展開時に単語分割を起こさない1始まり配列・連想配列と`collect`を備える。
一方でコアの肥大化を防ぐため、`pushd` / `popd`や外部コマンド別の補完定義は本体に入れず、`complete`・`bindkey`・`precmd` / `preexec`の最小限の拡張点だけを置いて`~/.zrshrc`側のシェル関数として書ける構成にした。

対話モードではEmacsモード・POSIX viモードの行エディタ、履歴ゴースト補完、再帰的な構文ハイライト、プロセスグループ単位のジョブ制御（`fg` / `bg` / `Ctrl-Z`）に加え、`echo "$x"`や空配列への`[ -n "$arr" ]`を実行前に意味論を変えず警告する。
継承`environ`のゼロコピー遅延参照や`no_main`エントリ、タイトループのゼロアロケーション高速経路により、`hyperfine`での計測では起動0.80 ms（69 syscalls）・5万回ループ25.0 msと`dash`（0.86 ms・34.9 ms）を上回る速度で動いている。
設計と計測結果はZennの記事「[依存ゼロのRust標準ライブラリだけでdashより速いPOSIX.1-2024準拠シェル「zrsh」を作った](https://zenn.dev/mikan_919/articles/zrsh-zero-dep-posix2024-shell)」にまとめている。
