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
npmとGitHub Releasesに`v1.1.0`まで公開している。

通常の`import { Hono } from "hono"`で書いたコードをそのまま入力に取り、静的ルートは`switch (pathname)`と`Context`を作らないインライン処理や定数JSONの事前文字列化へ、動的ルートはアロケーションを抑えたSegment Trieへ落とす。
コールバック付きの公式ミドルウェア（`cors`・`csrf`・`bearerAuth`・`basicAuth`）や`await next()`後にレスポンスを加工する自作ミドルウェアの融合、`@hono/zod-validator`（Zod v4 AST）からのRPCクライアント入出力型推論、`hono/jsx`と`jsxRenderer`の事前コンパイル、複数ファイルに分かれた`app.route()`の平坦化に対応し、`Bun.serve()`の実HTTP計測でも全5シナリオでHono v5を上回るスループットを確認した。

ViteとBunのプラグインとして組み込めるほか、静的に追いきれない動的なルート登録を見つけた場合は警告を出しつつ実行時のHonoへ逃がすようにした。
変換の仕組みと実戦ドッグフーディングの記録はZennの記事「[Pyris v1.0.0](https://zenn.dev/mikan_919/articles/pyris-v1-zero-context-aot)」および「[Pyris v1.1.0 — 5ラウンドの実戦ドッグフーディングと全HTTPシナリオ超えの舞台裏](https://zenn.dev/mikan_919/articles/pyris-v1-1-dogfooding-and-http)」に、実ソケット計測と上流差分テストによる品質保証の考え方はZenn Book「[コードを読まないままAIと開発して踏んだ地雷と、破綻させない外堀の作り方](https://zenn.dev/mikan_919/books/ai-dev-without-reading-code)」にまとめている。
