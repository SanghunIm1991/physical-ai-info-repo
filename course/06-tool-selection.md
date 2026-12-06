# 第6章 ツールの選び方

Jetson Thor でフィジカルAIを作るとき、道具の候補は数多くあります。この章では、道具の名前を覚えるのではなく、「何を決めれば、道具が絞れるのか」を学びます。決める順番は、(1) ロボットの頭脳をどんな形にするか、(2) Thor の上でモデルを何で動かすか、(3) ロボットのソフトウェアを何でつなぐか、(4) 学習とシミュレーションを何で行うか、の4つです。

- 前提: [第2章](02-isaac-sim.md)（Isaac Sim と Isaac Lab の関係）、[第5章](05-jetson-thor.md)（JetPack の層）
- 確認日: 2026-12-04。版は確認日の時点のもので、道具の顔ぶれは変わりやすい分野です。
- この章にはコマンドの実行はありません。
- 選び方の軸と、表の「向いている場面」「良い点」「デメリット」は、各道具の公式の文書をもとにした、このリポジトリの整理です（開発元の主張は、その旨を書いています）。

## 0. 学習目標

1. ロボットの頭脳の4つの形（部品の組み合わせ・強化学習の方策・VLA・VLM）を区別し、作りたいロボットに合う形を選べる。
2. Thor の上の推論の道具（TensorRT・TensorRT Edge-LLM・vLLM・llama.cpp と Ollama）の違いを説明し、モデルの種類と目的から選べる。
3. Isaac ROS の3つの導入の形（Docker・仮想環境・直接）の違いを説明できる。
4. 学習とシミュレーションの道具を、目的と手元の計算機から選べる。

## 1. 全体像 — 決める順番

道具の選び方は、上流の決定が下流の候補を絞る、という順につながっています。

| 順 | 決めること | 決めると絞れるもの | この章の節 |
|---|---|---|---|
| 1 | ロボットの頭脳の形 | 学習の道具、モデル、推論の道具 | 2節 |
| 2 | Thor の上でモデルを何で動かすか | 変換の手順、性能 | 3節 |
| 3 | ロボットのソフトウェアを何でつなぐか | センサー・制御の部品、導入の形 | 4節 |
| 4 | 学習とシミュレーションを何で行うか | 必要な計算機（第3章の道筋） | 5節 |

いちばん大事なのは1番めです。「どんなモデルで動かすか」が決まらないうちに推論の道具を比べても、比べる軸が定まりません。

## 2. ロボットの頭脳の形

ロボットの「見る → 考える → 動く」（入門書の「認識・計画・制御」）を、どんな部品で実現するかには、大きく4つの形があります。1台のロボットで組み合わせることもよくあります。

| 形 | 何か | 向いている場面 | 主な道具 |
|---|---|---|---|
| A. 部品の組み合わせ | 自己位置の推定・地図・物体の位置の推定・経路や腕の動きの計画を、それぞれ専用の部品で作ってつなぐ。従来からのロボットの作り方 | 動きの正しさを部品ごとに確かめたい、移動ロボット、決まった物のつかみ | Isaac ROS（カメラによる自己位置の推定と地図づくりの Visual SLAM、3D の地図と障害物の把握の nvblox、物の位置と姿勢の推定の FoundationPose、腕の動きの計画の cuMotion など）、ROS 2 |
| B. 強化学習の方策 | シミュレーションの中の試行錯誤で学ばせた、小さなネットワーク。センサーの値から関節の指令を、短い周期で出す | 歩行・バランス・器用な手の動きなど、式で書きにくい速い制御 | Isaac Lab（学習）、LEAPP（書き出し）、Isaac ROS Deploy（実機での実行） |
| C. VLA | 映像と言葉の指示から、動作を直接出す大きなモデル | 言葉で指示を変えたい、いろいろな物の扱い、人型ロボット | Isaac GR00T（N1.7 など）、その追加学習と TensorRT への変換 |
| D. VLM の推論 | 映像を見て、状況の理解・作業の計画を言葉で出す大きなモデル。動作そのものは出さない | 作業の段取りを決める、異常に気づく、人と言葉でやり取りする | Cosmos Reason など、Thor の上の推論の道具（3節） |

用語を確認しておきます。**方策**（policy）は、観測から動作を決める規則で、強化学習ではネットワークとして学ばせます。**VLA**（Vision-Language-Action）は、映像と言葉から動作を出すモデル、**VLM**（Vision-Language Model）は、映像と言葉を扱い、言葉で答えるモデルです。

### 形の選び方

選ぶときの問いは次の3つです。

1. **指示は固定か、言葉で変えたいか**: 同じ作業を繰り返すなら A か B で足りることが多い。作業の内容を言葉で変えたいなら C か D が候補になる。
2. **動きの速さはどれくらい要るか**: 歩行のバランスのように速い周期の制御は B が担う。C の VLA は、1回の推論で、この先の複数の時間の刻み（ステップ。制御の1回分の時間）の動作をまとめて出す作り（Isaac GR00T N1.7 は 40 刻み分）で、速い周期の制御とは役割が違う。
3. **動きの正しさを、どう確かめたいか**: A は部品ごとに入出力を確かめられる。B・C は、シミュレーションと実機で多数回試して、成功の率で確かめることになる。

組み合わせの例として、人型ロボットでは、VLA（C）が出す指令の下で、全身のバランスを別の制御器が取る構成が使われています。例えば、NVIDIA の研究所の全身の制御の基盤（GR00T-WholeBodyControl）の「分離型の全身の制御」は、下半身を強化学習の方策（B）、上半身を逆運動学（手先の目標の位置から関節の角度を計算する方法）で動かすもので、Isaac GR00T N1.5・N1.6 で使われました（[`topics/gr00t.md`](../topics/gr00t.md)）。

## 3. Thor の上でモデルを何で動かすか — 推論の道具

学習したモデルを、そのまま Thor で動かすと、遅かったり、メモリを使いすぎたりします。そこで、Thor の GPU に合わせて変換・最適化する道具を使います。下の表に出てくる**量子化**は、モデルの数値を短いビット数（FP8・FP4・INT4 など）で表して、計算を速くし、メモリを減らす手法です（詳しくは表の後で説明します）。Jetson AI Lab（Jetson で AI を動かす手引きとモデルの一覧のサイト。ページの末尾に NVIDIA の著作権の表示がある）と開発元の技術記事に出てくる、Thor 向けの主な道具は次のとおりです。

| 道具 | 何か | 向いているモデル | 良い点 | デメリット |
|---|---|---|---|---|
| TensorRT | 学習したモデル（ONNX などの形式）を、その GPU 向けに最適化した「エンジン」に変換して実行する。JetPack に含まれる | 方策・VLA・画像の認識など、形の決まったネットワーク | 速く、量子化（FP8・FP4 など）も使える | エンジンは作った GPU の世代（アーキテクチャ）に合わせたもので、ほかの世代の GPU では作り直す。変換で対応しない処理があると手直しが要る |
| TensorRT Edge-LLM | 言語のモデル（LLM）と VLM を、Jetson のような機器の上で効率よく動かすための、オープンソースの C++ の SDK（JetPack 7.1 の時期に公開） | 機器に組み込む LLM・VLM | 量子化（FP8・NVFP4・INT4）に対応し、Python 中心の道具より余分な負荷と大きさが小さい（開発元の説明） | C++ で組み込む作業が要る。Jetson AI Lab のモデルの一覧で対応するモデルは確認日の時点で少ない |
| vLLM | LLM・VLM を、サーバーとして動かし、要求を受けて答えを返す、広く使われるオープンソースの道具 | 対話・計画に使う LLM・VLM | Jetson AI Lab のモデルの一覧全体で、対応するモデルが最も多い。開発元の Thor の性能の表も vLLM で測っている | サーバーとして常に動くので、メモリを多く使う。制御の周期のような短い応答の用途には向かない |
| llama.cpp・Ollama | LLM を手軽に動かすオープンソースの道具。Jetson AI Lab の Ollama の手引きは Thor を対象に含み、Ollama は内部で llama.cpp を使うと説明している。モデルの一覧には、llama.cpp で Thor に対応するモデルもある | 試しに LLM を動かす | 導入と試すまでが短い | 最適化の度合い・対応する量子化は、TensorRT 系とは違う。製品に組み込むときは改めて比べる |

量子化をすると、精度は下がることがあるので、量子化の前後で、作業の成功の率を比べます。Thor は FP4 の計算に対応した GPU を持つので（第5章の1節）、FP4 系の量子化（NVFP4）が速さに効きます。例えば、Isaac GR00T の展開の手引きの表では、Thor の上で TensorRT にすると 1 回の推論が約 77 ms、さらに一部を NVFP4 に量子化すると約 36 ms でした（カメラ 2 台の条件。作業の成功を測ったものではない）。

### 推論の道具の選び方

- **形 B（強化学習の方策）・形 C（VLA）**: TensorRT が基本。Isaac GR00T は、TensorRT への変換の手順（ONNX への書き出し → エンジンの作成 → 元のモデルとの出力の一致の確かめ）を用意している。強化学習の方策は、LEAPP で書き出したものを Isaac ROS Deploy が NVIDIA Triton（推論のサーバーの道具）で動かす形が用意されている。
- **形 D（VLM の推論）**: 試すなら vLLM（モデルの一覧で対応するモデルが多い）。製品として機器に組み込み、メモリと応答の時間を詰めるなら TensorRT Edge-LLM を検討する。Jetson AI Lab には、Cosmos Reason2（8B）を TensorRT Edge-LLM で Thor の上で動かす手引きがある。
- **まず LLM に触れてみたい**: Ollama・llama.cpp が最も手早い。

### コンテナで配られる道具の扱い

Thor 向けの多くの道具は、コンテナで配られます（NGC、Jetson AI Lab の手引き）。コンテナは、Thor の JetPack 7 系に対応したものを選びます。JetPack 5・6 の時代のコンテナは、Thor では動かないことが多い点に注意します（第5章の2節）。Jetson AI Lab の手引きが参照する `jetson-containers`（Jetson 向けのコンテナを作る道具）は、個人のアカウントの GitHub のリポジトリにあり、確認日の時点で読んだページには、NVIDIA の公式の製品かどうかは書かれていませんでした。

## 4. ロボットのソフトウェアを何でつなぐか — ミドルウェア

### ROS 2 と Isaac ROS

**ROS 2** は、ロボットのソフトウェアの部品（ノード）どうしを、トピック（データの流れ）でつなぐための枠組みです。センサーの読み取り・認識・計画・制御を別々のノードとして作り、組み合わせられます。**Isaac ROS** は、ROS 2 で使う、NVIDIA の GPU で速く動くパッケージの集まりです。

確認日の時点の Isaac ROS の最新は 5.1.0（2026-11-16）で、次の条件で動きます。

| 項目 | 内容 |
|---|---|
| 対応する ROS 2 の版 | Lyrical Luth（Isaac ROS 5.0.0 で移行） |
| Jetson | Jetson Thor（T5000・T4000）と Jetson Orin。JetPack 7.2（5.1.0 で JetPack 7.2.1 に対応）。NVMe の SSD 128 GB 以上 |
| x86_64 の PC | Ampere 世代以降の NVIDIA の GPU（手引きの表の GPU の欄に「8 GB RAM 以上」とある）、Ubuntu 24.04、空きの容量 32 GB 以上、CUDA 13.2 以上、ドライバ 595 以上 |
| DGX Spark | DGX OS 7.2.3 |

x86_64 の PC の条件は、Isaac Sim（RT コアのある GPU・GPU のメモリ 16 GB 以上）より軽いことに注目してください。Isaac ROS のソフトウェアの開発や、Isaac Sim を使わない試験（記録したセンサーのデータを再生して確かめるなど）は、Isaac Sim を動かせない PC でも進められます。Isaac Sim につなぐ SIL（第2章の7節）には、Isaac Sim を動かす計算機が別に要ります。

Isaac ROS は、導入の形を3つ用意しています（形と中身は Isaac ROS の文書の「開発の環境」による。表の良い点とデメリットは、このリポジトリの整理）。

| 形 | 何をどこに入れるか | 良い点 | デメリット |
|---|---|---|---|
| Docker | すべてをコンテナの中に入れる。NVIDIA が NGC に用意したイメージを使う | 計算機の環境を汚さず、チームで同じ環境をそろえやすい。RealSense のカメラは確認日の時点でこの形だけが対応（Isaac ROS 5.0.0 のリリースノートの制約の欄） | コンテナの操作に慣れが要る。ほかの道具と組み合わせるときに、コンテナの間のつなぎを考える必要がある |
| 仮想環境（Virtual Environment） | Python の部分だけを切り離し、Debian のパッケージは計算機に直接入れる | Docker を使わずに、Python の衝突だけを避けられる | 計算機の環境に部品が入る |
| 直接（Bare Metal） | すべてを計算機に直接入れる | 構成が単純で、ほかの道具と組み合わせやすい | 計算機の環境が汚れ、版の衝突が起きやすい。作り直しが大変 |

最初は **Docker の形**から始めるのが無難です（このリポジトリの判断。チームで同じ環境をそろえやすく、計算機を汚さないため）。デメリットは、コンテナの操作の学習が要ることと、複数のコンテナをつなぐ構成を後で考える必要があることです。

### センサーのデータの処理 — Holoscan と DeepStream

- **Holoscan SDK**: センサーのデータを、流れとして受け取り、GPU で処理する SDK。Ethernet でつないだカメラなどのデータを GPU のメモリへ直接送る Holoscan Sensor Bridge（第5章の1節）と組み合わせ、多数のセンサーを低い遅れで扱うときの候補。
- **DeepStream SDK**: 映像の解析（物体の検出・追跡など）の処理をつなぐ SDK。監視カメラのような映像の解析が中心の用途の道具で、ロボットの開発では、映像の処理が主な仕事になる場合の候補。

ROS 2 と Isaac ROS で足りるうちは、ROS 2 で組み、センサーの数や遅れが問題になったときに Holoscan を検討する、という順が考えやすいでしょう（このリポジトリの整理）。

## 5. 学習とシミュレーションを何で行うか

学習とシミュレーションは、Thor ではなく、ほかの計算機で行います（第5章の5節）。頭脳の形（2節）ごとに、道具と、必要な計算機の目安は次のとおりです。

| 頭脳の形 | 学習の道具 | シミュレーションの道具 | 計算機の目安 |
|---|---|---|---|
| A. 部品の組み合わせ | 部品ごと（認識のモデルなら、Isaac Sim の Replicator で合成したデータで学習させることもある） | Isaac Sim（SIL・HIL）。Isaac Sim を使えないなら Gazebo など | Isaac Sim には RTX の GPU（16 GB 以上） |
| B. 強化学習の方策 | Isaac Lab 3.0（RSL-RL・skrl などのライブラリ） | Isaac Lab の中で Newton か PhysX（多くは Isaac Sim なしで動く）。Isaac Sim の RTX の描画や ROS 2 とのつなぎが要るなら Isaac Sim | GPU。Isaac Sim を使う場合は第3章の要件 |
| C. VLA | Isaac GR00T の追加学習（データは LeRobot の形式を拡張したもの） | Isaac Sim・Isaac Lab での評価（GR00T の大規模な評価の道具 Isaac Lab-Arena など） | 追加学習は GPU のメモリ 40 GB 以上を開発元が推奨（H100・L40） |
| D. VLM の推論 | 多くの場合、学習せずに使う。追加学習するなら各モデルの手引き | 映像を使った評価 | モデルの大きさによる |

ここで、第3章の道筋とつながります。手元に大きな GPU が無いなら、学習（特に C の追加学習）とシミュレーションは、クラウドの GPU の計算機（第3章の B）で行うことになります。B の強化学習の方策なら、Isaac Sim なしの Isaac Lab（第3章の D）で、手元の GPU から始められることがあります（GPU の要件は使う版の文書で確かめます）。

Isaac Lab・Isaac GR00T・Cosmos の使い方の詳細は、このリポジトリの [`topics/isaac-lab.md`](../topics/isaac-lab.md)・[`topics/gr00t.md`](../topics/gr00t.md)・[`topics/cosmos.md`](../topics/cosmos.md) にまとめています。

## 6. まとめ — 選び方の表

| 決めること | 最初の問い | よくある答え |
|---|---|---|
| 頭脳の形 | 指示は固定か、言葉で変えたいか。動きの速さは | 固定の作業 → A か B。言葉で変える → C か D。速いバランスの制御 → B を下の層に |
| 推論の道具 | モデルは方策・VLA か、LLM・VLM か | 方策・VLA → TensorRT。LLM・VLM → 試すなら vLLM、組み込むなら TensorRT Edge-LLM |
| ミドルウェア | ROS 2 の部品を使うか | ROS 2（Lyrical Luth）＋ Isaac ROS 5.1。導入はまず Docker の形 |
| 学習とシミュレーション | 頭脳の形と手元の計算機 | 方策 → Isaac Lab（多くは Isaac Sim なしで動く）。VLA → 40 GB 以上の GPU で追加学習。ROS 2 の試験 → Isaac Sim |

次は [第7章 Jetson Thor での開発のワークフロー](07-workflow.md) です。ここで選んだ道具を、段階ごとの手順に並べます。

## 出典

この章の説明は、次の資料を読んで、このリポジトリの言葉で書いたものです（文章・図の転載はしていません）。確認日は特に断らない限り 2026-12-04 です。

- Isaac ROS の版・対応・導入の形: [Isaac ROS のリリースノート](https://nvidia-isaac-ros.github.io/releases/index.html)・[Getting Started](https://nvidia-isaac-ros.github.io/getting_started/index.html)・[開発の環境](https://nvidia-isaac-ros.github.io/concepts/dev_env/index.html)
- Isaac ROS の主なパッケージ: このリポジトリの [`topics/nvidia.md`](../topics/nvidia.md#isaac-ros)（確認日 2026-10-18）
- TensorRT Edge-LLM: [T4000 と JetPack 7.1 の技術記事（2026-01-05）](https://developer.nvidia.com/blog/accelerate-ai-inference-for-edge-and-robotics-with-nvidia-jetson-t4000-and-nvidia-jetpack-7-1/)
- vLLM と TensorRT での Thor の性能の測り方: [Jetson Thor の発表の技術記事（2025-08-25）](https://developer.nvidia.com/blog/introducing-nvidia-jetson-thor-the-ultimate-platform-for-physical-ai/)
- Thor 向けの手引きと推論の道具の一覧: [Jetson AI Lab](https://www.jetson-ai-lab.com/)
- JetPack 7.2 の Holoscan・DeepStream の版: [JetPack 7.2 の配布のページ](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2)
- Isaac GR00T の構成・追加学習・TensorRT への変換・Thor での速さ: [Isaac GR00T の公式リポジトリ](https://github.com/NVIDIA/Isaac-GR00T)・[展開の手引き](https://github.com/NVIDIA/Isaac-GR00T/blob/main/scripts/deployment/README.md)（このリポジトリの [`topics/gr00t.md`](../topics/gr00t.md)、確認日 2026-11-13）
- LEAPP と Isaac ROS Deploy: [LEAPP での書き出しの公式の文書](https://isaac-sim.github.io/IsaacLab/v3.0.0/source/policy_deployment/05_leapp/exporting_policies_with_leapp.html)（確認日 2026-12-05）・[Isaac ROS Deploy の公式リポジトリ](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_deploy)（このリポジトリの [`topics/isaac-lab.md`](../topics/isaac-lab.md#leapp-と-isaac-ros-deploy)、確認日 2026-10-18）
- Isaac Lab 3.0 で Isaac Sim なしで動く部分: [Isaac Lab のリリースの一覧（GitHub）](https://github.com/isaac-sim/IsaacLab/releases)
