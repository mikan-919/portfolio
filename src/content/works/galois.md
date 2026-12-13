---
title: "Project Galois"
category: "other"
role: "Concept / Design"
description: "文脈が伸びても推論時の状態サイズを一定に保つ言語モデルの構造を、Rustと自作CUDAカーネルで試す研究開発エンジン。"
techStack:
    - "rust"
tags:
    - "LLM"
    - "Architecture"
    - "CUDA"
github: "https://github.com/mikan-919/galois"
githubVisibility: "public"
date: 2026-12-06
isComingSoon: false
---

文脈が長くなっても推論時の状態サイズが一定（`O(1)`）のまま動かし続けられる言語モデルの構造を探るため、外部クレートなしのRustと自作CUDA C++カーネルで組んだ研究開発エンジン。
カーネルには解析的な逆伝播と数値微分チェックを入れ、手元のRTX 5060 Ti 16 GB 1枚で学習と計測を回している。

要素技術は3段階に分けて確かめ、それぞれプレプリントとしてZenodoに公開した。
1つ目の[MES-KV](https://doi.org/10.5281/zenodo.25060605)では1つ前のQueryに寄せたKey-Shiftと重要度で入れ替える固定容量のNoPE KVスロットバンクを、2つ目の[MES-MoE](https://doi.org/10.5281/zenodo.25129971)では事実の記憶に向くNoPE MES-KVと状態追跡に向くHouseholder反射型TPR（`DTPR-H`）を4エキスパートのルーターで使い分ける構成を試した。
3つ目の[ICENet](https://doi.org/10.5281/zenodo.25142663)ではトークナイザを外し、UTF-8の状態機械と局所的な情報量（予測の驚き度）でバイト列を動的に束ねて不要なTrunk計算を飛ばすバイト単位モデルを組んでいる。

これらを合わせた255Mパラメータの`Galois 0.1`（`ICENet v2 × MES-MoE`）では、約18.8 MiBの一定状態のまま日本語・英語・コードの継続事前学習とオープンデータによる対話SFTまで通した。
GPU常駐のストリーミング生成では約485〜580 B/sで出力でき、先頭バイトがずれた入力からチャンク境界が再同期する振る舞いも確認している。
