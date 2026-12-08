---
title: "Rhodolite"
category: "other"
role: "Language Design"
description: "関数を跨いで要求が伝播する『切れない束縛』を言語機能として扱う、Rust製のプログラミング言語。"
techStack:
    - "rust"
tags:
    - "Programming Language"
    - "Compiler"
    - "WebAssembly"
github: "https://github.com/mikan-919/rhodolite"
githubVisibility: "public"
date: 2026-07-27
isComingSoon: false
---

関数呼び出しを跨いで依存の要求を伝播させ、呼び出し側の中継コードを増やさずに実装を差し替えられる独自言語。
DIコンテナをライブラリとして追加するのではなく、要求の推論と提供を言語の意味論として設計している。

処理系はRustで組んでおり、lexer・parser・型付きHIR・所有権検査・インタプリタ・CLIに加え、到達した関数を実装の組み合わせごとに特殊化してCore WebAssemblyへ直接生成するバックエンドを備えている。

設計の判断や背景はADRとして残している。
