# フィジカルAI 最新情報まとめ（日本語）

フィジカルAI（ロボットなど、実世界で身体を持って動く AI。Embodied AI とも呼ばれる）の最新情報を、日本語で整理するリポジトリです。テーマごとに、概要・一次情報へのリンク・ライセンス・確認日・状態をそろえて載せます。初めての人向けに、全体像をつかむための軽い入門書も添えます。

**ブラウザで読むサイト（GitHub Pages）: <https://sanghunim1991.github.io/physical-ai-info-repo/>** — このリポジトリと同じ内容を、サイトの形で読めます。

## ご利用の前に

- **この内容は Claude Code（AI）が下書きし、リポジトリの管理者が確認しています。** 新しい内容は、公開した後に確認することがあります。確認の後も、誤りが残っている可能性があります。使う前に、各項目のリンク先の一次情報で確かめてください。
- 載せているのは、各項目の **確認日** の時点の情報です。それ以降に変わっていることがあります。
- 「研究段階」の項目は、開発元が研究・試作向けとしている、論文の実装にとどまる、正式な版が出ていない、などの理由でそう判断したものです。企業の導入の事例（`topics/industry.md`・`topics/jetson-cases.md`）では、試験導入・実証・計画の段階のものを「試験導入」としています（基準は `docs/research_procedure.md`）。「実用」も含め、実際の製品や安全に関わる用途にそのまま使えることを意味しません。
- 論文・ブログ・製品ページの文章や図は転載していません。要約はこのリポジトリが自分の言葉で書いたもので、詳しくはリンク先を読んでください。

## 教材: Jetson Thor と Isaac Sim でのフィジカルAI開発

**[教材の入口（`course/`）](course/README.md)** — 入門書の次に読む、章立ての教材です。開発の全体像、Isaac Sim の仕組みと手元で動かせないときの道筋、Isaac Sim の始め方とできること、Jetson Thor の基礎、ツールの選び方、Jetson Thor を使った開発のワークフロー、Jetson の活用事例の読み解き、LLM などの頭脳をロボットの上と通信の先のどこに置くかの決め方を、このリポジトリの中だけで読み通せるように説明します（全9章と用語集。確認日 2026-12-04、第8章と第5章の T3000・T2000 の段落は 2026-12-05、第9章は 2026-12-06、第4章は 2026-12-06〜2026-12-07）。

## 構成

| ファイル | 内容 | 状況 |
|---|---|---|
| [`primer.md`](primer.md) | 入門書（フィジカルAIの全体像と用語。5〜10分で読める分量） | 公開 |
| [`course/`](course/README.md) | 教材（Jetson Thor と Isaac Sim でのフィジカルAI開発。全9章と用語集） | 公開 |
| [`topics/rai.md`](topics/rai.md) | RAI（ROS 2 上でエージェント型の AI 機能を組むフレームワーク） | 4項目 |
| [`topics/vlm.md`](topics/vlm.md) | VLM（画像と言語を扱うモデル）と、VLA との関係 | 9項目 |
| [`topics/simulator.md`](topics/simulator.md) | シミュレータ（ロボットの学習と開発のための仮想の空間）。分類と選ぶときの観点 | 8項目 |
| [`topics/industry.md`](topics/industry.md) | 業界ごとの導入の状況（製造業・販売業・自動車業・建設業・医療と介護） | 14項目 |
| [`topics/nvidia.md`](topics/nvidia.md) | NVIDIA のフィジカルAI開発技術（学習・シミュレーション・ロボットの上での実行の全体像） | 10項目 |
| [`topics/isaac-lab.md`](topics/isaac-lab.md) | Isaac Lab を使ったフィジカルAIの開発（エンジニア向け。環境の設計・学習・実機への展開の要点） | 9項目 |
| [`topics/cosmos.md`](topics/cosmos.md) | NVIDIA Cosmos を使ったフィジカルAIの開発（エンジニア向け。モデルの構成・動かし方・追加学習・ロボットでの使い方の要点） | 5項目 |
| [`topics/gr00t.md`](topics/gr00t.md) | Isaac GR00T を使ったフィジカルAIの開発（エンジニア向け。データの形式・追加学習・推論と実機への展開の要点） | 3項目 |
| [`topics/jetson-cases.md`](topics/jetson-cases.md) | Jetson の活用事例（Jetson Thor・IGX Thor を中心に、Jetson Orin を補足。何を載せて動かし、どの道具で作ったか） | 7項目 |
| [`topics/edge-cloud.md`](topics/edge-cloud.md) | ロボットの頭脳の置き場所（ロボットの上の計算機の大きさ・電力・速さ、頭脳の分け方、外で動かす仕組みと遅れへの対処、通信の規格と無線の注意点） | 11項目 |
| [`topics/archive/vlm.md`](topics/archive/vlm.md) | 古くなった項目（開発の停止、後継の登場など）の移し先（VLM） | 1項目 |
| [`CHANGELOG.md`](CHANGELOG.md) | 更新履歴 | — |
| [`templates/item.md`](templates/item.md) | 1項目の書式 | — |
| [`docs/research_procedure.md`](docs/research_procedure.md) | 情報の集め方・確かめ方の手順 | — |

## 各項目の読み方

テーマのファイルは、先頭に一覧表があり、その後に種類ごとの見出しで項目が並びます（`topics/industry.md` は業界ごと、`topics/nvidia.md` は技術の役割ごと、`topics/jetson-cases.md` は計算機ごと、`topics/edge-cloud.md` は観点ごとの見出しです）。各項目には次をそろえます。

| 欄 | 意味 |
|---|---|
| 概要 | 何であるかの要約（このリポジトリが書いたもの） |
| 一次情報 | 公式リポジトリ・論文・公式ドキュメント・開発元の発表へのリンク |
| 種類 | OSS／論文／製品／データセット／事例（企業の導入の事例）／報告（統計・政府の資料）／解説 |
| ライセンス | OSS・データ等のライセンス（開発元の表記のとおり。該当しない場合は「—」） |
| 状態 | 研究段階／実用。事例は試験導入／実用。報告・解説は「—」（判断の基準は `docs/research_procedure.md`） |
| 確認日 | 一次情報を確かめた日（YYYY-MM-DD） |
| 情報源 | 一次／二次（二次情報は解説記事など。その旨を明記する） |

## ライセンス

このリポジトリの文章（入門書・要約・説明）は [CC BY 4.0](LICENSE)（Creative Commons Attribution 4.0 International）で提供します。出典として、このリポジトリの名前と URL を示してください。

リンク先の資料、および資料の題名・製品名・ロゴなどの権利は、それぞれの権利者にあります。このライセンスの対象ではありません。
