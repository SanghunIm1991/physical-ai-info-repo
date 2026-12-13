# 更新履歴

追加・見直し・アーカイブへの移動を、新しいものを上にして記録します。日付は YYYY-MM-DD です。

## 2026-12-13

- 間章の第4章へのリンクの切れを直した（生成のスクリプトのリンクの書き換えの順番の誤り）。`topics/robots.md` の「ほかの製品」の節で、一覧・比較のページから取った行にそう書き、要約でしか読めなかった値に［要確認］を付けた。この節の名前を「追加の候補（浅い調査）」に改め（6ジャンルより浅く調べた候補で、種類は6ジャンルの中と外の両方を含むため）、既存の項目と重なる名前（OP3・myAGV・H1・KXR-A3S）を外した（間章にも反映）。手順書に、生成した文書のリンクの点検を足した。間章は、`topics/robots.md` の［要確認］を管理者が確かめるのを待たずに公開した（下の行の「教材の間章は、その確認の後に書く」を置き換える。経緯は QA表）。
- 教材に間章「学習用のロボット」（`course/interlude-robots.md`）を追加した。`topics/robots.md` の各項目を、ジャンルごとの表（製品・価格の目安・状態）と、製品ごとの折りたたみの詳細に写し、学習者に向けた前置き・学習目標・読み方・まとめを添えた。`course/README.md` の読む順番の表、`README.md` の教材の段落と構成の表、第11章の結びに間章を足した。
- `topics/robots.md` の末尾に「ほかの製品（既存のメーカーの製品群から。浅い調査）」の節を追加した。載せたメーカーが扱う、6ジャンルの外の製品（ハンド・グリッパー、移動台車にアームを載せたもの、車輪と脚、机の上のロボット、教育用のキットなど）を、製品のページを開けた25行の表と、名前だけの候補に分けて載せた。原文での確かめ直しはしていない。
- 新しいテーマ `topics/robots.md`（学習用のロボット）を追加した。研究室でフィジカルAIを学ぶための市販のロボット64項目を、アーム（15）・双腕（5）・ヒューマノイドと二足歩行（10）・四足歩行（10）・AMR（16）・ドローン（8）に分け、価格・載っている計算機・ソフトウェアの対応（LeRobot・ROS 2・Isaac）・販売・技適・供給の手がかり・メリットとデメリットを並べた。リンクと内容は 2026-12-12〜13 に調べた時点のもので、最新かは確かめていない。確かめられなかった欄は［要確認］として残し、管理者が確かめる。教材の間章は、その確認の後に書く。
- `templates/item.md` に、`topics/robots.md` の項目の欄の例外を書き足した。README の構成の表に行を足した。

## 2026-12-08

- 教材に第11章「DGX Spark」を追加（中身〈GB10・CPU と GPU で共有する 128 GB のメモリ・通信口・DGX OS〉、性能の数字の読み方〈Jetson T5000 との比較、メモリの帯域から LLM の生成の速さの上限を見積もる方法、開発元の推論と追加学習の表〉、Isaac Sim・Isaac Lab 3.0.0・Isaac GR00T で対応していること・していないこと、Jetson Thor への橋渡し、手元の PC からの使い方〈NVIDIA Sync・SSH・DGX Dashboard・コンテナ〉と版の組み合わせ）。図を1つ追加（`img/course_dgx_spark.svg`）。第10章の結びから第11章へ案内し、用語集に12語を足し、DGX Spark の行を更新。
- `topics/nvidia.md` に DGX Spark の項目を追加し、冒頭の「今回は載せていないもの」に、DGX Spark だけは載せる旨を書き足した（管理者の判断）。
- 教材の第10章「特集 VLM と VLA」を組み直した。2節を、LLM で大きさが決まっている所（幅と辞書）・入口に足す層・出口の2つの方法と足す層・どの層を学習させるか・「層を足すのか、0 を流すのか」への答え、の順にし、元からある部分と足す部分を色で分けた図を1つ追加（`img/course_vla_layers.svg`）。4節の3を、次元をそろえる3つのやり方（上限まで 0 で埋める・機体ごとに層を持つ・名前で選び出して並べ直す）に広げた。6節「Isaac Lab と Isaac Sim でのつなぎ方」を新しく足し（Isaac Lab 3.0.0 の行動の項の次元と変換、Isaac Lab-Arena 0.4.0 の GR1 の例での GR00T の追加学習と関節の対応、Isaac Sim 6.2.0 の IO 記述子と ROS 2 の関節の指令）、元の6〜8節を7〜9節に送った。学習目標・確認の一覧・まとめ・出典を合わせて直した。Llama の論文、GR00T N1 の論文、Isaac Lab・Isaac Lab-Arena・Isaac Sim の公式の文書とソースコードで確かめた。用語集の「VLM・VLA のつなぎ方」の節に9語を足し、教材の入口と README の第10章の説明と確認日を直した

## 2026-12-07

- 教材に第10章「特集 VLM と VLA」を追加（代表的なモデル〈PaLM-E・RT-2・OpenVLA・π0・Isaac GR00T N1 と N1.7・SmolVLA・Helix・Gemini Robotics ER 2・Cosmos-Reason2〉の入力と動作の表し方、カメラ・ロボットの状態・言葉の指示をネットワークに入れる形、出力を正規化を戻し、動作の系列から選び、制御器〈ros2_control・LeRobot〉を通してアクチュエータへ届けるまで、学習と動かすときにそろえるもの）。図を1つ追加（`img/course_vla_pipeline.svg`）。各モデルは論文〈arXiv の HTML の版〉と開発元の発表で、制御の道具は ros2_control の Jazzy の文書と LeRobot の手引きで確かめた。第9章の結びから第10章へ案内し、用語集に「VLM・VLA のつなぎ方」の節（15語）を足した
- 教材に第4章「Isaac Sim を始める」を追加（導入の形の選び方〈ワークステーション・pip・コンテナ〉、初回の起動と互換性の確認、画面の見方、最初の2つの手引き、3つの開発の方法、付属の例とロボットの素材、公式の Top 5 の流れ、つまずきやすい点）。図を1つ追加（`img/course_isaac_sim_start.svg`）。公式の文書は、版を固定した Isaac Sim 6.2.0 の版で確かめた
- 第4章を第3章の後に挿入するため、これまでの第4〜8章を第5〜9章に番号を振り直した（ファイル名も `05-jetson-thor.md`〜`09-edge-cloud.md` に変更）。教材・README・`topics/` の章番号とリンクを直し、用語集に第4章の13語を足した。これまでの記録（この更新履歴と QA表）の章番号は、記録した時点の番号のまま残している

## 2026-12-06

- `topics/edge-cloud.md` を追加（ロボットの頭脳の置き場所。ロボットの上の計算機3項目〈Jetson の大きさと消費電力、Jetson の生成 AI の速さの表、TensorRT Edge-LLM の性能の表〉、頭脳の分け方2項目〈Figure の Helix、Gemini Robotics On-Device〉、外で動かす仕組みと遅れへの対処2項目〈openpi の遠隔の推論、Real-Time Chunking〉、通信4項目〈ITU-R の 5G の最低要件、ローカル5G の概要、Wi-Fi CERTIFIED 7、ROS 2 の DDS の調整（無線）〉）
- 教材に第8章「頭脳をどこに置くか」を追加し、図を1つ追加（`img/course_edge_cloud.svg`）。第7章の結びから第8章へ案内し、用語集に「頭脳の置き場所と通信」の節（17語）を足した

## 2026-12-05

- `topics/jetson-cases.md` を追加（Jetson の活用事例。Jetson Thor・IGX Thor の事例5項目〈FANUC の人をよけるロボット、Caterpillar の Cat AI Assistant、Boston Dynamics の Atlas、Agility Robotics の Digit、Hexagon の AEON〉と、Jetson Orin の事例2項目〈Zipline の配送のドローン、SandStar の AI の自動販売機〉。名前だけが挙がっている企業は一覧の外にまとめた）
- `topics/nvidia.md` に IGX Thor の項目を追加し、Jetson Thor の項目に、2026-07-15 に発表された T3000・T2000 を追記した
- 教材に第7章「Jetson の活用事例」を追加し、図を1つ追加（`img/course_jetson_cases.svg`）。第4章に T3000・T2000 を追記し、第6章の結びから第7章へ案内した。用語集に Jetson Orin・IGX Thor・Yocto・模倣学習・機能安全を足した
- `topics/isaac-lab.md` の全項目を確かめ直した（Isaac Lab 3.0.0 が 2026-10-20 に正式に公開されたことを反映し、Isaac Lab 3.0 の状態を「実用」に変更。版の選び方の表と選び方の軸、互換性のない変更、RSL-RL〈6.0.0〉・skrl〈2.1.2〉・Isaac Lab-Arena〈0.4〉・LEAPP と Isaac ROS Deploy の状態を更新。公式の文書の URL を、文書のサイトから無くなった `release/3.0.0` の版と、次の版の開発中になった `main` の版から、版を固定した `v3.0.0`・`v2.3.2` に差し替えた。アクチュエータのモデル・模倣学習の数値・歯車の挿入の教訓の記述を、出典どおりに直した）
- `topics/simulator.md` の Isaac Sim と Isaac Lab の状態を、Isaac Lab 3.0.0 の公開に合わせて直した
- 教材の第3章の `nvidia-smi` の期待する結果を、表示の例から文章の説明に直した。用語集・第5章の LEAPP の URL・第6章の出典の書き方・第2章の `topics/isaac-lab.md` の時点の注記を直した

## 2026-12-04

- 教材 `course/` を追加（Jetson Thor と Isaac Sim でのフィジカルAI開発。第1章 開発の全体像、第2章 Isaac Sim の仕組み、第3章 Isaac Sim を動かす道筋、第4章 Jetson Thor の基礎、第5章 ツールの選び方、第6章 Jetson Thor での開発のワークフロー、用語集）。図を4つ追加（`img/course_*.svg`）
- GitHub Pages で読むための設定 `_config.yml` を追加。README から教材へ案内した

## 2026-11-13

- `topics/cosmos.md` を追加（NVIDIA Cosmos を使ったフィジカルAIの開発。エンジニア向けの開発の要点〈版と系譜・2つの塔の構成・動かす・追加学習・ロボットでの使い方・注意点〉と5項目: Cosmos Framework、Cosmos Curator、Cosmos Evaluator、Cosmos 3 の作例集、Cosmos 3 の開発元の技術解説）
- `topics/gr00t.md` を追加（Isaac GR00T を使ったフィジカルAIの開発。エンジニア向けの開発の要点〈版の変遷・構成・データの形式・機体のタグ・追加学習・推論と実機への展開・評価・ライセンス〉と3項目: GR00T-WholeBodyControl、LeRobot の GR00T 対応、DreamZero）
- `topics/vlm.md` の Cosmos 3 と Isaac GR00T を確かめ直した（GR00T N1.7 の段階の表記が資料によって違うこと、N2 が未公開であることを追記し、新しいファイルへ案内した）。`topics/nvidia.md`・README・入門書から新しいファイルへ案内した

## 2026-10-18

- `topics/isaac-lab.md` を追加（Isaac Lab を使ったフィジカルAIの開発。エンジニア向けの開発の要点〈版の選び方・環境の設計・アクチュエータのモデル・強化学習・模倣学習・実機への展開〉と9項目: Isaac Lab 3.0、RSL-RL、skrl、Isaac Lab Mimic と SkillGen、Isaac Lab-Arena、LEAPP と Isaac ROS Deploy、HOVER、Isaac Lab の技術報告、歯車の挿入の方策の学習と ROS での展開）。`topics/simulator.md`・`topics/nvidia.md` から案内した

- `topics/nvidia.md` を追加（NVIDIA のフィジカルAI開発技術。3つの計算機と各技術の位置づけの説明と9項目: 3つの計算機の構成、Alpamayo、Omniverse と OpenUSD、PhysX、AlpaSim、Isaac GR00T のデータ生成の設計図、Physical AI データセット、Isaac ROS、Jetson Thor）。項目の種類に「データセット」を加えた
- `topics/vlm.md` の Cosmos 3 を確かめ直した（小型の Edge が 2026-07 に公開されたことを反映）

## 2026-10-17

- `topics/industry.md` を見直し（事例の状態を「実用／試験導入」に変更、鹿島建設の A4CSEL を試験導入に変更、選び方と載せていないものを明記、Mercedes-Benz とコマツの記述を一次情報で確かめ直した）。`topics/simulator.md` の選び方の説明を正した
- `topics/industry.md` を追加（業界ごとの導入の状況。業界横断1・製造業2・販売業2・自動車業4・建設業3・医療と介護2の14項目）。項目の種類に「事例」「報告」を加えた
- `topics/simulator.md` を追加（シミュレータの分類と選ぶときの観点の説明と8項目: MuJoCo、Newton、Isaac Sim と Isaac Lab、ManiSkill、Genesis World、Gazebo、O3DE、シミュレータと世界モデルの総説）。入門書の案内も更新
- 入門書 `primer.md` を追加（全体像・3つの働き・技術の地図〈図〉・テーマの位置づけ・用語集）
- `topics/vlm.md` を追加（VLM と VLA の関係の説明と9項目）。後継が出ていた Cosmos-Reason2 は `topics/archive/vlm.md` に置いた
- `topics/rai.md` を追加（RAI 本体、agentic-mobile-manipulator、RAI の論文、RHO の論文の4項目）
- リポジトリの骨組みを作成（README・LICENSE・更新履歴・項目の書式・調べ方の手順書）
