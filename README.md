# クリーンルーム動画スタジオ

医療者教育・医療広報のショート動画シリーズを、**クリーンルーム方式**で作るためのブラウザ用ツールです。

論文やガイドラインの文章をそのまま使わず、事実と数値だけを「事実カード」に書き出し、そのカードだけを根拠に台本を作ります。台本の各場面がどのカードにもとづくかが残るため、監修と訂正がしやすく、著作権の問題も避けられます。

**使ってみる**：https://hm-cmed.github.io/cleanroom-video-studio/

インストールは要りません。Chrome か Edge の最新版で開いてください。作業の内容は、使っているブラウザの中だけに保存されます。

> [!CAUTION]
> **事実カード（[cleanroom-facts](https://github.com/hm-cmed/cleanroom-facts) の事実票を含む）の多くは、専門家（専門医等）の監修を受けていません。**
> 医学的内容を含む動画は、**必ず専門家が監修したうえで制作し、監修が完了したものだけを配信してください。**
> 本レポジトリの利用により生じたいかなる不利益についても、**責任は利用者にあり、提供者は一切の責任を負いません**（[DISCLAIMER.md](DISCLAIMER.md)）。

## 作業の流れ

| 工程 | すること | 主に担う人・道具 |
|---|---|---|
| 1 企画 | 責任者・公開範囲・高リスク素材（段階0）と、学習目標（段階1）を決める。リスク区分（低・中・高・停止）を自動で表示 | あなた |
| 2 事実カード | 公開中の事実票（cleanroom-facts）を領域・言葉で探して取り込む。足りない分はチャットAIへの調査依頼文を作る（依頼文には公開中の事実票の場所が入り、AI はまずそこを確かめる）→ 答えを貼る → 形式を自動点検 → 人が一次資料で確かめて確認者・確認日を記入（段階2〜5） | チャットAI＋あなた |
| 3 シリーズ構成 | 回ごとにカードを2〜3枚割り当て、回の学習目標と自分で決めた構成を書く | 自動＋あなた |
| 4 台本 | 事実カードと学習目標だけを材料に、依頼文 → 貼り付け → 根拠カード・数字・禁止表現・字幕の速さを自動照合（台本を直すと自動で照合し直し、「もう一度照合する」ボタンもある。不合格の項目には直し方を表示）。AI の利用と人が直した場面を記録（段階6） | チャットAI＋自動 |
| 5 監修・監査 | 監修者が字幕と根拠カードを見比べ、監査担当が類似性と権利を確認（段階8・様式4）。両方そろうと承認。承認後に台本を変えると承認は外れる | 監修者・監査担当 |
| 6 動画 | 音声を先に用意し、その長さに合わせて場面を切り替えて書き出す | 自動 |
| 7 公開 | 最終チェックリスト、権利表示（CC BY など）、出典・監修者・版・AI作成の表示を入れた説明文、記録様式を含むシリーズ一式（ZIP）（段階9） | 責任者 |
| AIに頼む | ブラウザだけではできない作業の依頼文を、Claude Code・Codex・その他向けに出す | コード生成AI |

### 「AIに頼む」で案内する作業

- 高音質のナレーションで動画を一括作成する（自分のパソコンで。`local/` を使う）
- WebM の動画を MP4 に変換する
- 事実カードの文献番号（DOI・PMID）とライセンスを API で照合する → 結果をブラウザに貼り戻す
- 新しい挿絵（SVG）を作る → ブラウザに貼り戻す
- 自分の団体のサイトとして公開する（GitHub Pages）
- 定期的な自動作成の仕組みを作る（上級）
- 自分専用の動画制作パイプラインを作る（上級。`agent-kit/` を使う）

## 上級：コード生成AIで自分専用のパイプラインを作る（`agent-kit/`）

[`agent-kit/`](agent-kit/README.md) は、ダウンロードしてコード生成AI（Claude Code、Codex 等）に渡すだけで、自分のパソコン上に縦型ショート動画の制作パイプラインを実装できるキットです。HTMLで描いたアニメーションを Playwright で1コマずつ撮影し、ffmpeg で動画にします。日本語ナレーション、語ごとに同期する字幕、セーフゾーン・音量（−14 LUFS）の自動レビューまでを1文の指示から行い、医学的な主張は cleanroom-facts の事実票（`agent-kit/tools/fetch_facts.py` で取得）を根拠にします。

- フォント・音源・音声ライブラリ・外部ソフトは同梱せず、入手先とライセンスを [agent-kit/THIRD_PARTY.md](agent-kit/THIRD_PARTY.md) にリンクで示しています。
- 動画ごとに専門家の監修記録の雛形を出力し、監修が終わるまで「配信不可」として扱います。SNS への自動投稿の機能はありません。

## フォルダ

| 場所 | 中身 |
|---|---|
| `index.html` `app.js` `render.js` `prompts.js` | ブラウザで動くスタジオ本体（ビルド不要） |
| `config.js` | 表示の設定（アプリ名、開発者、助成の表記、ライセンス）。団体で使うときはここを書き換える |
| `sample.js` | 見本の事実カード6件と台本1本（架空の団体「サンプル消化器ケア協会」の広報用という想定。内容は Rome V にもとづく） |
| `local/` | 自分のパソコンで動画を一括作成するプログラム（Python・ffmpeg） |
| `agent-kit/` | コード生成AIに渡して、自分専用の制作パイプラインを実装させるキット（上級） |
| `DISCLAIMER.md` | 免責事項と、配信前の専門家監修についての注意 |
| `CLAUDE.md` `AGENTS.md` | このレポジトリでコード生成AI に作業させるときのルール |

## 自分の団体で使う

1. このレポジトリをフォークし、Settings → Pages で `main` ブランチのルートを公開します。
2. `config.js` の `appName` や `developer` を書き換えます。助成の表記（`grants`）は、元の開発の記録として残してください。
3. 手順が分からないときは、スタジオの「AIに頼む」→「自分の団体のサイトとして公開する」を開くと、使う AI に合わせた依頼文が出ます。

## 準拠するマニュアル

制作の手順は、『著作権等に配慮した教育コンテンツ作成マニュアル』Version 1.2（公開版、札幌医科大学 医療人育成センター 教育開発研究部門、制定 2026年7月16日・改訂 2026年10月20日）の標準作業手順（段階0〜9）に沿っています。このツールは、複数の資料から事実を取り出して新しく作る「独立創作型」を支援します。既存の出版物を許諾を得て動画化する「許諾型」は対象外です。

書き出す ZIP の `records/` には、マニュアルの記録様式に対応するファイルが入ります。

| ファイル | 様式 |
|---|---|
| `form1_fact_verification.csv` | 様式1 事実抽出・検証票 |
| `form2_rights_ledger.csv` | 様式2 素材・権利台帳 |
| `form3_independent_creation.md`、`ai_log.csv` | 様式3 独立創作記録と生成AIの利用記録 |
| `form4_audit_<回>.md` | 様式4 類似性・公開前監査票（監修の記録を含む） |
| `final_approval.md` | 10．最終チェックリストと最終承認 |

## 守るルール（クリーンルーム方式）

1. 論文やガイドラインの文章・表・図を写さない。事実と数値だけを自分の言葉で書く。
2. 数値は一次資料で確かめたものだけ。二次資料から取ったものはそう書いておく。
3. 文献番号（DOI・PMID）やライセンスは、確かめられたものだけを書く。
4. 有料の論文・書籍・出版社の PDF の全文を、許諾なく AI に読み込ませない。患者情報・個人情報・試験問題を AI に入力しない。
5. 台本の各場面には根拠のカードIDを付ける。カードにない数字は足さない。AI を使った記録を残す。
6. 公開は、監修と類似性の監査を経て承認された動画だけ。AIで作ったこと、出典、版を示す。
7. 一般向けでは薬の名前を出さず、実在の人物の映像や声、ロゴを使わない。

本ツールは制作の手順を支援するもので、医学的内容の正確さや、権利侵害がないことを保証するものではなく、法律上の助言でもありません。公開する内容の最終判断は各団体の責任者・監修者が行い、高額・商用・大規模公開・権利関係が不明な案件・国外公開は、所属機関の法務・知財担当または弁護士に確認してください。

## セキュリティ

作業内容は利用者のブラウザの中だけに保存され、開発者には送られません。対策と残っている課題は [SECURITY.md](SECURITY.md) にまとめています。

## 助成

本レポジトリ（ブラウザ版のスタジオ、`local/`、`agent-kit/`）は、次の助成の一部を利用して制作しました。

- 公益財団法人 中山隼雄科学技術文化財団　2025年度助成研究（A）重点研究（A-1）「人間性・社会性を高めるゲーム2」、2026年ワークショップ延長助成
  研究課題「生成AIを活用したゲーム性の高い医学教育コンテンツの開発と公開」（研究代表者：三原 弘）
- 公益財団法人 医学教育振興財団　2025–2026年度 助成
  研究課題「動画生成AIによって生成された医療教育用シナリオ動画によるワークショップ型授業が医療系学生の自己評価に与える影響」
- 札幌医科大学　2026年度 札幌医科大学研究・学術支援事業（支援事業）学術振興事業 助成
  研究課題「北海道医療人教育施設とのオンライン連携システムの構築」

### Acknowledgments

This work was partly supported by the following grants:

- Hayao Nakayama Foundation for Science & Technology and Culture, FY2025 Research Grant (A), Priority Research (A-1) "Games that Enhance Humanity and Sociality 2" and 2026 Workshop Extension Grant: "Development and Public Release of Highly Game-Based Medical Education Content Using Generative AI" (Principal Investigator: Hiroshi Mihara)
- Japan Medical Education Foundation (JMEF), Research Grant 2025–2026: "The Impact of Workshop-Based Classes Using AI-Generated Medical Education Scenario Videos on Medical Students' Self-Assessment"
- Sapporo Medical University, FY2026 Research and Academic Support Program, Academic Promotion Grant: "Development of an Online Collaboration System with Healthcare Professional Education Institutions in Hokkaido"

The foundation names follow each foundation's website. The English names of the grant programs and the English titles of the Hayao Nakayama Foundation and Sapporo Medical University projects are translations, as no official English versions are published.

## 開発

三原 弘（札幌医科大学 医療人育成センター）

事実カードの作り方と照合の手順は、[cleanroom-facts](https://github.com/hm-cmed/cleanroom-facts) で事実カードを作った経験にもとづいています。cleanroom-facts の事実票は、事実カードの工程の「公開中の事実票から選ぶ」で、領域や言葉で探してそのまま取り込めます（2026年11月28日時点で約4,000件、専門家の監修済みは0件）。

## ライセンス

- プログラム：MIT License（`LICENSE`）
- 説明文と見本データ（`sample.js`、`README.md` など）：CC BY 4.0
- `agent-kit/` のコードは MIT License、説明文は CC BY 4.0。第三者のソフトウェア・素材は同梱せず、それぞれのライセンスに従う（`agent-kit/THIRD_PARTY.md`）。
- 外部ライブラリ：js-yaml（MIT）、JSZip（MIT または GPLv3 から MIT を選択）を CDN から読み込みます。
- フォント：Google Fonts の BIZ UDPGothic、Zen Kaku Gothic New、JetBrains Mono（いずれも SIL Open Font License）。
