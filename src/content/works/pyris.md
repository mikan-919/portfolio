---
title: "Pyris"
category: "other"
role: "Concept / Design"
description: "Hono互換のTypeScriptアプリをRust（oxc）で静的解析し、ビルド時に単一のfetchハンドラへ変換するAOTコンパイラ。"
techStack:
    - "rust"
    - "typescript"
    - "bun"
tags:
    - "Compiler"
    - "Hono"
    - "Web"
github: "https://github.com/mikan-919/pyris"
githubVisibility: "public"
date: 2026-12-08
isComingSoon: false
---

Hono互換のTypeScript / TSXアプリケーションをRust（`oxc`）で静的解析し、ルーティング表やミドルウェアの連鎖をビルド時に単一のESM `fetch(req)`ハンドラへ変換するAOT（事前）コンパイラ。
npmとGitHub Releasesに`v0.5.1`まで公開している。

通常の`import { Hono } from "hono"`で書いたコードをそのまま入力に取り、静的ルートは`switch (pathname)`と`Context`を作らないインライン処理や定数JSONの事前文字列化へ、動的ルートはアロケーションを抑えたSegment Trieへ落とす。
`hono/cors`や`secureHeaders`、`@hono/zod-validator`、自作ミドルウェアの融合に加え、`hono/jsx`と`jsxRenderer`の文字列結合への事前コンパイルや、複数ファイルに分かれた`app.route()`の平坦化に対応する。

ViteとBunのプラグインとして組み込めるほか、静的に追いきれない動的なルート登録を見つけた場合は警告を出しつつ実行時のHonoへ逃がすようにした。
変換の仕組みと計測結果はZennの記事「[Hono互換のアプリをRust（oxc）でAOTコンパイルする「Pyris」を作った](https://zenn.dev/mikan_919/articles/pyris-hono-aot-compiler)」に、実ソケット計測と上流差分テストによる品質保証の考え方はZenn Book「[コードを読まないままAIと開発して踏んだ地雷と、破綻させない外堀の作り方](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code)」にまとめている。
