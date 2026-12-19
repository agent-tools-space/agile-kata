---
name: agile-kata
description: Run agent work through the Agile Kata four steps — understand the direction or challenge, grasp the current condition, establish the next target condition, and experiment by comparing predictions with results. Use when starting implementation, investigation, review, or other work that changes files or depends on verification, and when the work's direction or premises change midway.
---

# Agile Kata

作業をアジャイルのカタの4ステップで進めるための、エージェント向けの運用を定める。カタとしての各ステップの意味は [agile-kata.md](references/agile-kata.md) を参照する。

## 1. ありたい姿やチャレンジを捉える

- ありたい姿やチャレンジを依頼から読み取れない場合や、解釈が複数ある場合は、ユーザーに問う。

## 2. 現在の状態を把握する

- 解決策を選ぶ前に、ありたい姿に関わる実態を観察する。
- 次の目標となる状態は、観察で確かめた事実を起点に置く。

## 3. 次の目標となる状態を設定する

- 道筋を最初に決め切らない。現在の状態からありたい姿へ向かう途中の、到達したかを短い期間で確かめられる状態を1つ置く。到達点の近さは、変更量ではなく、到達を確かめるまでの期間で決める。
- 到達したかを何で確かめるか（通るテスト、得られる出力、答えられる問いなど）を、置く時点で決める。

## 4. 実験すること

- 目標となる状態に向けて、一度に1つずつ試す。
- 試す前に、期待する結果を観察可能な形で1行示す。ファイルの読み取りや検索などの探索、機械的な変更、結果で次の一手が変わらない操作では書かない。
- 結果が予測と違った場合は、次を試す前に、差から分かったことを1行示し、次の試行で何を確かめるかを決める。設計・試行・レビューで、選んだ手段に想定外の実装・権限・検証負担が伴うと分かったら、対策を足す前に、今の目標と制約を満たす、より単純な手段を検討する。目標への到達を短い期間で確かめられないと分かったら、手順3で次の目標となる状態と検査方法を置き直す。

## 繰り返し

- 目標となる状態に到達し、依頼の範囲内で作業を続ける場合は、ありたい姿に照らして次の目標となる状態を置く。
