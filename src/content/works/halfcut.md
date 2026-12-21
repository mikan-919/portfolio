---
title: "Halfcut"
category: "desktop app"
role: "Concept / Design"
description: "トークナイザ不要の定数メモリ言語モデルGalois-03aを常駐デーモンで動かす、外部依存ゼロRust製の日本語IME。"
techStack:
    - "rust"
tags:
    - "IME"
    - "LLM"
    - "Windows TSF"
github: "https://github.com/mikan-919/halfcut"
githubVisibility: "public"
date: 2026-12-20
isComingSoon: false
---

トークナイザを使わない定数メモリ（`O(1)`）のUTF-8バイト列モデル`Galois-03a`を常駐デーモン`halfcutd`で共有し、Windows 10/11（TSF COM DLL）とLinux（Fcitx5 / IBusブリッジ）から動かす日本語IME。
コアエンジン・常駐デーモン・Windows TSF DLLのすべてを外部クレートなしのRust 2024で組んでいる。

Mozc OSS辞書とSCOWL英単語表を引くViterbi / A*ラティスを`Galois-03a`でリランクする構成により、`半角/全角`を切り替えずに日英混在文を打てる自動日英認識と、入力中にちらつきを抑えて漢字へ変えるライブ変換、追加辞書なしで子音骨格（`nhng` → `日本語`など）を展開する母音省略入力に対応する。
また確定（`<COMMIT>`）のたびに逆伝播なしの連続可塑性`ZBT`が約2.35 MiBの一定セッション状態のまま固有名詞やコード識別子を学習する。

Windows側では起動中のGUIアプリがインプロセスのTSF DLLを掴み続ける制約を避けるため、バージョン別の不変スロット配置とIPC経由のモデルホットリロードを組み合わせ、OSを再起動せずに更新できるようにした。
