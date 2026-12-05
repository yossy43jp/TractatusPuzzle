# TRACTATUS LOGICO-PUZZLICUS

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

> *"1.13 Die Tatsachen im logischen Raum sind die Welt."*  
> *"1.13 The facts in logical space are the world."*  
> *"1.13 論理空間のなかの諸事実が世界である。"*

ルートヴィヒ・ウィトゲンシュタインの『論理哲学論考（*Tractatus Logico-Philosophicus*）』をモチーフにした、論理空間構築型の落ち物パズルゲームです。  
A falling-block puzzle game inspired by Ludwig Wittgenstein's *Tractatus Logico-Philosophicus*.

**[▶ Play on GitHub Pages](https://yossy43jp.github.io/TractatusPuzzle/)**

---

## 概要 / Overview / Überblick

- **🇯🇵 日本語:** 「名（ものと性質）」を縦に重ねて要素命題（真・偽・ナンセンス）を作り、縦方向の否定（`¬`）反転や横方向の選言（`∨`）と組み合わせて、**世界ブロック（🍎🐕3️⃣）**で周囲8マスの照合および8方向波及連鎖を発火させましょう。トートロジー（`p ∨ ¬p` 等）を成立させると豪華演出と高得点ボーナスが獲得できます。
- **🇺🇸 English:** Combine *Names* (Objects & Properties) vertically to form elementary propositions (True, False, or Nonsense), flip truth values vertically with `¬` or connect formulas horizontally with `∨`, and trigger 8-cell verification & 8-directional cascading waves using the **World block (🍎🐕3️⃣)**. Tautologies (such as `p ∨ ¬p`) grant massive bonus points.
- **🇩🇪 Deutsch:** Kombiniere *Namen* (Gegenstände & Eigenschaften) vertikal zu Elementarsätzen (Wahr, Falsch oder Unsinn), kehre Wahrheitswerte vertikal mit `¬` um oder verbinde Formeln horizontal mit `∨`, und löse mit dem **Welt-Block (🍎🐕3️⃣)** Kettenreaktionen in alle 8 Richtungen aus. Tautologien (wie `p ∨ ¬p`) bringen hohe Bonuspunkte.

---

## 主な特徴 / Features

- **3×3 論理空間マトリクス / Logical Space Matrix (True 3 : False 4 : Nonsense 2)**
  - **対象 / Objects:** 🍎 リンゴ (Apple / Apfel), 🐕 ポチ (Fido / Bello), 3️⃣ 3
  - **性質 / Properties:** 赤い (is red / ist rot), 大きい (is big / ist groß), 素数である (is prime / ist prim)
- **縦圧縮＆縦`¬`反転合体 / Vertical Compression & Vertical `¬` Negation Flip**
  - 名（ものと性質）が上下に隣接すると1マスの命題カードに合体します。
  - 否定演算子（`¬`）と有意味な命題（真・偽）が上下に隣接すると合体し、真理値と色が反転します（横並びの `¬` は不発）。
- **特殊ブロック / Special Blocks**
  - **🌍 世界ブロック / World (`🍎🐕3️⃣`):** 周囲8マスの「真」または横方向の選言（`∨`）・トートロジー（`p ∨ ¬p` 等）の論理式を照合・消去し、消去されたブロックの**周囲8方向**に隣接する別の真式・トートロジーへ段階的に連鎖波及します（単独の「偽」命題は壁として残留・世界ブロック自体は常時消滅）。
  - **👓 哲学者ブロック / Philosopher:** 8手周期で出現し、周囲8マスの「ナンセンス命題」と「孤立した論理演算子（`¬` `∨`）」を一掃します。
- **日・英・独 3言語対応 / Multilingual (`JP` / `EN` / `DE`)**
  - 画面右上の言語ボタンから、盤面上のブロック（犬名：ポチ / Fido / Bello 等）を含めてリアルタイムに切り替え可能です。
- **Web Audio API サウンド / Procedural Audio**
  - 外部音声ファイル不要のタイプライター風効果音とミニマルBGMを搭載（ON/OFF切替対応）。
- **PC & スマートフォン完全対応 / Responsive UI**
  - PCのキーボード操作およびスマートフォンの縦画面1画面フィットUI・タッチ操作の両方に対応しています。

---

## 操作方法 / Controls

| Action | PC (Keyboard) | Mobile (Touch) |
| :--- | :--- | :--- |
| **左右移動 / Move** | `←` `→` / `A` `D` | `←` `→` ボタン / 盤面スワイプ |
| **高速落下 / Soft Drop** | `↓` / `S` | `↓` ボタン / 下スワイプ |
| **即着地 / Hard Drop** | `Space` / `↑` | `drop` ボタン |
| **右回転 / Rotate CW** | `X` / `W` | `右回転` ボタン / 盤面タップ |
| **左回転 / Rotate CCW** | `Z` | `左回転` ボタン |
| **ホールド / Hold** | `C` / `Shift` | `HOLD` ボックスタップ |

---

## ライセンス / License

This project is licensed under the **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** License.  
© 2026 yossy43jp — クレジット（`yossy43jp` および本リポジトリへのリンク）を表示すれば、商用・非商用を問わず自由な共有・改変・再配布が可能です。
