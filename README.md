# 🐛 Bug Investigation & HTML Report Skill

> **不具合調査レポート生成スキル** — 本番環境の不具合を構造化された手順で根本原因まで調査し、顧客／協力会社向けの高品質な HTML レポートを自動生成する [Claude Code](https://claude.com/claude-code) 用スキルです。

複雑な不具合調査を、コードベースやステークホルダーに不慣れな人でも**再現可能**にすることを目的としています。9 つのフェーズと明示的な「Exit Gate（通過条件）」により、コンテキスト確認をスキップしたり、根本原因が確定する前に報告書を作り始めたりするのを防ぎます。

---

## 📄 生成されるレポートのサンプル

このスキルは、下記のような **1280×720 のスライド形式 HTML レポート（標準 13 ページ）** を生成します。
題材は「CSV エクスポート機能で 1,000 件を超えるデータが無言で打ち切られる不具合」のサンプルです。

### 表紙 / エグゼクティブサマリー

| 表紙 (Cover) | エグゼクティブサマリー |
|:---:|:---:|
| ![表紙](assets/screenshots/slide-01.png) | ![サマリー](assets/screenshots/slide-02.png) |

### 根本原因の特定（ファイル・行番号レベル）

![根本原因](assets/screenshots/slide-05.png)

### AsIs / ToBe シーケンス図（インライン SVG）

| AsIs（現状の処理） | ToBe（改善後の処理） |
|:---:|:---:|
| ![AsIs](assets/screenshots/slide-06.png) | ![ToBe](assets/screenshots/slide-07.png) |

### 想定 Q&A テーブル

![Q&A](assets/screenshots/slide-09.png)

> 全 13 ページのスクリーンショットは [`assets/screenshots/`](assets/screenshots/) に格納されています。

---

## ✨ このスキルの特長

- **段階的な情報収集** — 一括分析ではなく、Tier 1 → Tier 2 → Tier 3 と必要なファイルだけを順に確認
- **根本原因の確定が先、ドキュメント化は後** — 仮説検証を経てから報告書を書き始める
- **読み手に合わせたコミュニケーション** — 顧客／技術協力会社／社内で語彙・トーンを切り替え
- **誠実なセルフレビュー** — 「完璧主義モード」に陥らず、本当の欠陥と許容可能な設計トレードオフを区別
- **プレッシャー耐性** — 「もう進めて」「他にファイルない」に流されず、根拠を示して必要な確認を行う

---

## 🔄 9 フェーズ・ワークフロー

| # | フェーズ | アウトプット | Exit Gate（通過条件） |
|---|---|---|---|
| 1 | コンテキスト確認 | 読み手・トーン・関係者・既存分析の確定 | 5 項目すべてにユーザーが明示回答 |
| 2 | 事実確認 | 検証済みのチケット内容・再現手順 | チケット原文の貼り付け／必須項目の確定 |
| 3 | 既存分析のレビュー | ベンダー／協力会社の仮説の妥当性検証 | 「既存分析なし」の明言、またはレビュー完了 |
| 4 | ファイル一覧と Tier 分類 | 関連度別にグルーピングした候補ファイル | ユーザーから実際のファイル一覧を受領 |
| 5 | 反復的ファイル調査 | コードレベルの根本原因仮説 | ファイルパス＋行番号で原因を一文で説明でき、全挙動を説明できる |
| 6 | 根本原因 + セルフレビュー | 確定した根本原因とエッジケース | セルフレビューを明示的に実施し分類済み |
| 7 | 想定 Q&A の事前準備 | 事前回答付きの Q&A（目標 10 件） | 具体回答付きで 10 件作成 |
| 8 | 意思決定の収束 | 合意された対応方針 | ユーザーが選択肢を明示的に決定 |
| 9 | HTML レポート生成 | 動作する HTML レポート（標準 13 ページ） | 全フェーズの成果をテンプレートに反映し納品 |

> **最も危険なスキップは Phase 5 → 6。** 根本原因をファイルパス＋行番号付きの一文で説明でき、かつチケットが記述する**すべての挙動**を説明できるまで、Phase 6 へ進みません。

---

## 🚀 使い方（Claude Code スキルとして）

1. このリポジトリをスキルとして配置します（例: プロジェクトの `.claude/skills/` 配下、またはグローバルの `~/.claude/skills/`）。

   ```bash
   git clone https://github.com/enomoso-pm/bug-investigation-report.git \
     ~/.claude/skills/bug-investigation-report
   ```

2. Claude Code で不具合チケットを共有し、調査・報告書作成を依頼すると、`SKILL.md` の `description` に記載されたトリガー（Backlog / Jira / GitHub Issues / Redmine のチケット分析、競合状態の調査、顧客向け報告書の作成など）に応じてスキルが起動します。

3. Claude が 9 フェーズに沿って調査を進め、最終的に [`assets/report_template.html`](assets/report_template.html) をベースにした HTML レポートを生成します。

> フォルダ名 `bug-investigation-report` がスキルの呼び出し ID となるため、英語のまま維持しています。

---

## 📁 リポジトリ構成

```
bug-investigation-report/
├── README.md                      # このファイル（索引）
├── SKILL.md                       # ワークフロー本体（9 フェーズ定義・原則・アンチパターン）
├── assets/
│   ├── report_template.html       # 13 ページの HTML レポートテンプレート（記入済みサンプル）
│   └── screenshots/               # サンプルレポートの各ページ画像
└── references/
    ├── phase_details.md           # 各フェーズの詳細手順
    ├── tier_strategy.md           # ファイルの Tier 1/2/3 分類ヒューリスティクス
    ├── self_review.md             # Phase 6 セルフレビュー用チェックリスト
    ├── qa_patterns.md             # Phase 7 の Q&A パターン集
    └── template_guide.md          # HTML テンプレートの記入ガイド
```

| ファイル | 読むタイミング |
|---|---|
| [`SKILL.md`](SKILL.md) | スキルの全体像・原則を把握したいとき |
| [`references/phase_details.md`](references/phase_details.md) | 特定フェーズの手順詳細が必要なとき |
| [`references/tier_strategy.md`](references/tier_strategy.md) | ファイルを Tier 1/2/3 に分類するとき |
| [`references/self_review.md`](references/self_review.md) | Phase 6 のセルフレビュー直前 |
| [`references/qa_patterns.md`](references/qa_patterns.md) | Phase 7 で Q&A を起草するとき |
| [`references/template_guide.md`](references/template_guide.md) | HTML テンプレートを記入するとき |
| [`assets/report_template.html`](assets/report_template.html) | 報告書作成のベースとなるテンプレート |

---

## 🧭 設計思想（Critical Principles）

1. **十分なコンテキストなしに着手しない** — 不明点は推測せず必ず確認する（Phase 1 は必須）
2. **フェーズをスキップしない** — 各フェーズの成果が次フェーズの入力になる
3. **根本原因が確定するまで最終報告書を書かない** — 誤った原因の上に作られた美しい報告書は無報告より有害
4. **能動的な提案を歓迎する** — 「Tier 1 ファイルを今いただけますか」等を待たずに提案する
5. **不確実性を明示する** — 弱い根拠の仮説や修正案のエッジケースは正直に列挙する
6. **セルフレビューで完璧主義に陥らない** — 管理可能なエッジケースを「致命的」と呼ばない
7. **読み手に合わせて専門用語を翻訳する** — 非技術者向けには用語集をセーフティネットとして添える

---

🤖 このスキルおよび本 README は [Claude Code](https://claude.com/claude-code) で整備されています。
