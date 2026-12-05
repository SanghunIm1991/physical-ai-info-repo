# 第4章 Jetson Thor の基礎

名前の手がかり: Jetson（NVIDIA の組み込み向けの計算機の製品群の名前）＋ Thor〈北欧神話の雷の神の名〉

Jetson Thor は、ロボットに載せて AI を動かすための、NVIDIA の計算機です。この章では、Thor がどんな計算機なのか、その上で動く土台のソフトウェア（JetPack）が何を含むのか、届いた開発キットをどう準備するのか、電力と性能をどう管理するのかを説明します。第5章でツールを選び、第6章でワークフローを組むための土台の章です。

- 前提: [第1章](01-overview.md)（ロボットの上での実行の役割）
- 確認日: 2026-12-04（1節の T3000・T2000 の段落は 2026-12-05）。確認日の時点で、Jetson AGX Thor 開発キットの最新の JetPack は 7.2.1（Jetson Linux 39.2.1）です。版の表（3節）は、版の表が公開されている JetPack 7.2 のものです。
- 期待する結果の出どころ: この章のコマンドの「期待する結果」は、公式の文書の記述から想定したもので、実際に動かした表示ではありません。

## 0. 学習目標

1. Jetson Thor の部品（T5000・T4000）と開発キットの違い、主な仕様を説明できる。
2. JetPack が含むもの（OS・CUDA・TensorRT など）と、その上に載るもの（Isaac ROS など）を区別できる。JetPack 7 で変わった点を挙げられる。
3. 開発キットを、USB メモリから導入し、JetPack の部品と Docker を整えるまでの流れを説明できる。
4. 電力のモード・最大のクロック・使用状況の監視の3つの道具の役割を説明できる。

## 1. Jetson Thor とは

Jetson Thor は、**部品（モジュール）**として売られる計算機です。手のひらほどの基板に、CPU・GPU・メモリが載っています。ロボットの会社は、この部品を、自分のロボットに合わせて作った基板（キャリアボード。電源・端子・カメラの接続口などを持つ）に差して使います。

開発の始めには、部品とキャリアボードと電源がそろった**開発キット**（Jetson AGX Thor Developer Kit）を使います。開発キットは、上位の部品 T5000 に、NVMe の SSD（1 TB）とネットワークの端子などを付けたものです。

部品は2種類あります（開発元の公表の値）。

| | T5000 | T4000 |
|---|---|---|
| AI の計算の性能（FP4、疎な行列） | 2,070 TFLOPS | 1,200 TFLOPS |
| GPU | Blackwell 世代 | Blackwell 世代（T5000 より小さい） |
| CPU | Arm Neoverse-V3AE、14 コア | Arm Neoverse-V3AE、12 コア |
| メモリ | 128 GB（LPDDR5X、273 GB/s） | 64 GB（LPDDR5X、273 GB/s） |
| 消費電力の範囲 | 40〜130 W | 40〜70 W |
| 25 ギガビットの Ethernet | 4 本分 | 3 本分 |
| 開発キット | あり（T5000 を使う） | — |

T4000 は、T5000 と同じ大きさで、端子の並びも互換です。同じキャリアボードに、どちらの部品も載せられる作りです。

さらに 2026-07-15 には、より小さな部品 T3000（メモリ 32 GB、FP4 で 865 TFLOPS）と T2000（メモリ 16 GB、FP4 で 400 TFLOPS）が発表されました。提供は 2027 年の第1四半期の予定で、確認日の時点ではまだ買えません。開発元によれば、T3000 は T5000 のおよそ半分の大きさと電力で、複数の種類のデータを扱う推論では T5000 に近い性能が出るとしています（消費電力の範囲は発表に書かれていません）。開発キットは、JetPack 7.2.1 から、T3000 のふるまいを模擬できます。部品の大きさをどう選ぶかの事例は、第7章の5節の4にあります。

表の「TFLOPS」は、1 秒あたりに行える浮動小数点の計算の回数（兆の単位）で、計算の性能の目安です。「FP4」は、数値を 4 ビットで表す計算の形式です。数値を短いビット数で表すほど、同じ回路で多くの計算ができ、メモリも少なくて済みますが、精度は下がります。Thor の GPU は、FP4 と FP8（8 ビット）を切り替えながら計算する仕組み（Transformer Engine）を持ちます。性能の数字は、表す形式（FP4・FP8・FP16）と、行列に 0 が多いことを生かす計算（疎）かどうかで大きく変わるので、比べるときは同じ条件の数字どうしで比べます。

### ロボットの計算機としての特徴

第1章で、ロボットの上の計算機には「小さく、電力が限られ、センサーに直結でき、決まった時間内に応答する」ことが求められると書きました。Thor は、そのために次の仕組みを持ちます（開発元の説明による）。

- **カメラの接続**: カメラを、専用の配線（MIPI CSI-2）で最大 6 台（仮想チャネルを使えば最大 32 台）、Ethernet でつなぐ仕組み（Holoscan Sensor Bridge）で最大 20 台つなげる。Holoscan Sensor Bridge は、センサーのデータを GPU のメモリへ直接送る。
- **GPU の分割（MIG）**: GPU を、互いに干渉しない複数の区画に分けられる。例えば、制御に使う推論と、重い言語のモデルの推論を別の区画に置き、片方が重くなってももう片方の応答が遅れないようにする。JetPack 7.2 の時点では T5000 で「技術の試用（technology preview）」の扱い。
- **リアルタイムのカーネル**: 処理を決まった時間内に終えることを優先する、Linux のカーネルの設定（Preemptable Realtime Kernel）を用意している。

## 2. ソフトウェアの層

![Jetson Thor のソフトウェアを下から積み上げた図。いちばん下が「Jetson Thor のハードウェア（T5000・T4000）」、その上が「Jetson Linux（Ubuntu 24.04・Linux カーネル 6.8）」、その上が「計算の部品（CUDA・cuDNN・TensorRT・VPI など）」、その上が「用途ごとの SDK（Isaac ROS・Holoscan・DeepStream）」、いちばん上が「自分のアプリとモデル（ROS 2 のノード、GR00T などのモデル）」。点線の枠が、JetPack が提供する範囲（Jetson Linux と計算の部品の2段）を囲む。その上の2段は別に入れる](../img/course_thor_stack.svg)

<details>
<summary>同じ図（mermaid版）</summary>

```mermaid
flowchart TB
    APP["自分のアプリとモデル<br>ROS 2 のノード、GR00T などのモデル"]
    SDK["用途ごとの SDK<br>Isaac ROS・Holoscan・DeepStream"]
    subgraph JP["JetPack が提供する範囲"]
        direction TB
        LIB["計算の部品<br>CUDA・cuDNN・TensorRT・VPI など"]
        OS["Jetson Linux<br>Ubuntu 24.04・Linux カーネル 6.8"]
    end
    HW["Jetson Thor のハードウェア<br>T5000・T4000"]
    APP --> SDK
    SDK --> LIB
    LIB --> OS
    OS --> HW
```

</details>

**JetPack** は、Jetson の上で動く土台のソフトウェアの一式です。図のとおり、OS（Jetson Linux）と、GPU で計算するための部品をまとめて提供します。その上に、用途ごとの SDK（ソフトウェアの開発の道具の一式）と、自分のアプリが載ります。

### JetPack 7.2 の版の表

| 部品 | 版 | 何をするものか |
|---|---|---|
| Jetson Linux | 39.2 | Jetson 用の OS（Ubuntu 24.04 が土台、Linux カーネル 6.8） |
| CUDA | 13.2.1 | GPU で計算するための土台 |
| cuDNN | 9.20.0 | ニューラルネットワークの計算の部品 |
| TensorRT | 10.16.2 | 学習したモデルを、その GPU で速く動く形に変換して実行する道具 |
| VPI | 4.1.3 | 画像の処理（ゆがみの補正・特徴点の追跡など）を速く行う部品 |
| DeepStream SDK | 9.1 | 映像の解析の処理をつなぐ SDK |
| Holoscan SDK | 3.9.0 | センサーのデータを流して処理する SDK |
| NVIDIA Container Toolkit | 1.19 | コンテナから GPU を使えるようにする道具 |
| Isaac ROS | （版の表では「近日」） | ROS 2 で使う、GPU で速く動くパッケージの集まり（第5章の4節） |

この表は JetPack 7.2 の公開時のものです。Isaac ROS は、版の表では「近日」でしたが、その後、Isaac ROS 4.6.0（2026-08-18）で JetPack 7.2 に、5.1.0（2026-11-16）で JetPack 7.2.1 に対応しました（第5章の4節）。

### JetPack 7 で変わったこと

Thor の JetPack 7 は、それ以前の Jetson（Orin の JetPack 6 まで）から、作りが大きく変わりました。古い資料を読むときに混乱しやすいので、要点を挙げます。

- **SBSA の構成になった**: Thor のソフトウェアは、Arm のサーバーの標準の構成（SBSA。Server Base System Architecture）に沿っています。開発元は、これで標準の Arm のサーバーに近い作りになったと説明しています。JetPack の主なページは、Thor では SBSA 向けのインストーラを使うよう案内しています。
- **CUDA が Arm の計算機の間で共通になった**: CUDA 13 から、Arm の計算機向けの CUDA の導入が1つにまとまった、と開発元は説明しています（Thor の発表の記事）。
- **コンテナの名前**: JetPack 7.0 の告知によれば、Thor では、以前の Jetson のコンテナの名前に付いていた「-igpu」の印が要らなくなった（告知の原文の綴りは「-ipgu」で、誤植と思われる）。
- **Orin も同じ土台に**: JetPack 7.2 で、Ubuntu 24.04・カーネル 6.8・CUDA 13 の土台が、Orin にも広がった。

Jetson の情報をネットで探すと、JetPack 5・6 の時代の手順（Ubuntu 20.04・22.04、別の導入の方法）が多く見つかります。Thor では、JetPack 7 の文書かどうかを、まず確かめてください。

## 3. 開発キットの導入の流れ

開発キットの準備は、JetPack 7 から、別の Linux の PC を使わずにできるようになりました。公式の手引き（Quick Start）の流れは次のとおりです。

### 用意するもの

- Windows・Mac・Linux のどれかの PC（空きの容量 25 GB 以上）。導入用の USB メモリを作るだけに使う。
- 16 GB 以上の USB メモリ。
- 開発キットにつなぐモニタと USB のキーボード（または、モニタを使わずに、デバッグ用の USB の端子から PC で操作する）。

### 手順の流れ

1. **導入用の USB メモリを作る**: 公式の配布のページから、JetPack の ISO イメージ（ディスクの中身をまるごと1つにしたファイル）を取得し、ディスクイメージを書き込む道具で USB メモリに書き込む。ISO のファイルを USB メモリにコピーするだけでは動かない。
2. **USB メモリから起動する**: 開発キットに USB メモリを差して電源を入れる。ファームウェアの更新を求められたら、飛ばさずに指示に従う。
3. **NVMe に入れる**: 起動の画面（GRUB）で「Install on NVMe」を選ぶ（公式の推奨）。導入は約 10 分で、終わると自動で再起動する。NVMe から起動する前に USB メモリを抜く（抜かないと、もう一度 USB メモリから起動することがある）。
4. **初期設定**: Ubuntu の初期設定（利用者の名前・パスワード・ネットワーク・時刻）を行う。
5. **JetPack の部品を入れる**: 次のコマンドで、CUDA・TensorRT などの部品をまとめて入れる。

```bash
sudo apt update

sudo apt install nvidia-jetpack
```

**期待する結果**（公式の文書の記述から想定。未検証）: `nvidia-jetpack` は、JetPack の部品をまとめて指す名前（メタパッケージ）です。多数のパッケージの取得と設定が続き、エラーなく終われば成功です。

ここで1つ注意があります。Ubuntu の標準のパッケージにある `nvidia-cuda-toolkit` は、**入れてはいけません**。これは Jetson 用の CUDA ではないので、公式の手引きが明示的に避けるよう書いています。CUDA は `nvidia-jetpack`（またはその中の個別の部品）で入れます。

最後に、入った版を確かめます。Isaac ROS の手引きは、次のコマンドで Jetson Linux の版を確かめるよう案内しています。

```bash
cat /etc/nv_tegra_release
```

**期待する結果**（公式の文書の記述から想定。未検証）: 1行目に `R39 (release)` と、版の残りの部分（`REVISION: ...`）が表示されます。見る所は `R39` で、Jetson Linux 39 系（JetPack 7.2 の系列）であることを表します。Isaac ROS の手引きは JetPack 7.2 の前提で `REVISION: 2.0` を挙げています。7.2.1 を入れた場合の値は、確認日の時点の文書では確かめられませんでした。

### Docker を整える

Thor でのロボットの開発では、多くの道具（Isaac ROS・推論の道具・モデル）がコンテナで配られます。公式の手引きによれば、USB メモリから入れた場合、コンテナから GPU を使うための道具（NVIDIA Container Toolkit）は、すでに入っています。そのうえで、次を行います。

1. Docker を入れる。公式の手引きは、Ubuntu の標準のパッケージではなく、Docker の公式の配布から入れるよう案内している。
2. Docker が NVIDIA のランタイム（コンテナに GPU を渡す仕組み）を使うよう設定し、既定のランタイムにする。こうすると、コンテナを起動するたびに GPU の指定を書かずに済む。
3. 自分の利用者を `docker` のグループに入れ、`sudo` なしで Docker を使えるようにする。

確かめには、NGC の PyTorch のコンテナを動かし、GPU の名前が「NVIDIA Thor」と表示されるかを見る例が、公式の手引きに載っています。具体的なコマンドは版で変わるので、使う版の公式の手引き（Docker の設定のページ）に従ってください。

## 4. 電力と性能の管理

Thor は、消費電力の範囲（T5000 で 40〜130 W）の中で、性能と電力のつり合いを選んで動かします。そのための道具が3つあります。

| 道具 | 何をするか | 使いどころ |
|---|---|---|
| `nvpmodel` | 電力のモードを選ぶ。モードごとに、使う CPU のコアの数・周波数の上限などが決まっている | 電池の容量や発熱に合わせて、電力の上限を決める |
| `jetson_clocks` | CPU・GPU・メモリのクロックを、今のモードで決まっている最大に固定する。実行した後は、再起動するまで `nvpmodel` でモードを変えられない | 性能を測るとき、応答の時間をそろえたいとき |
| `tegrastats` | メモリ・CPU・GPU の使用率、温度、電力のレールごとの消費電力（mW）を、一定の間隔で表示する | 実際にどれだけ使っているかを見る |

`tegrastats` の使い方の例です。

```bash
tegrastats --interval 1000
```

**期待する結果**（公式の文書の記述から想定。未検証）: 1 秒（1,000 ミリ秒）ごとに1行ずつ、メモリ（`RAM`）、CPU のコアごとの使用率と周波数、GPU の周波数（`GR3D_FREQ`）、部位ごとの温度（`...@45C` の形）、電力のレール（`VDD_...` の後に、今の値と平均の値を mW で）が表示されます。止めるには Ctrl＋C を押します。

モードの名前と中身は、Jetson Linux の開発の手引きの、Thor の電力のページに表で載っています。版で変わるので、使う版の表で確かめてください。3つの注意を挙げておきます（同じページによる）。

- **電源**: 開発キットは、付属の電源（最大 140 W）を前提に、電力の上限が決められている。付属のもの以外の電源で動かすなら、周波数やコアの数を下げた電力のモードを、自分で作る必要がある。
- **制約の無いモード（MAXN）**: 電力の上限を設けないモードで、試験的なものとされている。消費電力が決まった上限（T5000 で 130 W）を超えると、ハードウェアが周波数を絞るので、いつも最も速いモードとは限らない。長時間の重い処理に使うことは勧められていない。
- **性能の測り方**: 速さの数字を比べるときは、電力のモードと `jetson_clocks` の状態をそろえる。開発元の性能の表も、電力のモードを明記している（例えば Thor の発表の記事の表は、MAXN で測っている）。

## 5. Thor の上で、何をして何をしないか

第1章の3つの役割に照らすと、Thor の上でする仕事と、ほかの計算機に任せる仕事は次のように分かれます。

| Thor の上でする | ほかの計算機に任せる |
|---|---|
| センサーのデータの受け取りと前処理 | Isaac Sim でのシミュレーション（Jetson は要件に無い。第3章） |
| モデルの推論（TensorRT などで変換したもの） | 大きなモデルの追加学習（例えば Isaac GR00T の追加学習は、開発元が GPU のメモリ 40 GB 以上の GPU を勧めている） |
| ROS 2 のノードによる制御、HIL の試験（第2章の7節） | 大量の強化学習（Isaac Lab） |

Thor のメモリは 128 GB（T5000）と大きく、開発元は大きな言語のモデルの推論の速さも公表しています。それでも、Thor の役割は「ロボットの上での実行」であり、学習とシミュレーションの計算機の代わりではない、と考えておくと、ワークフローを組むときに迷いません。

## 6. まとめ

- Jetson Thor は部品（T5000・T4000）として売られ、開発には T5000 を使う開発キットを使う。T5000 はメモリ 128 GB、消費電力 40〜130 W。より小さな T3000・T2000 が 2027 年の第1四半期に出る予定。
- JetPack は、Jetson Linux（Ubuntu 24.04）と CUDA・TensorRT などの計算の部品をまとめた土台。Isaac ROS などの SDK と自分のアプリはその上に載る。JetPack 7 で SBSA の構成に変わり、古い資料の手順は使えないことが多い。
- 開発キットは、USB メモリから NVMe に入れ、`sudo apt install nvidia-jetpack` で部品を入れ、Docker を整える。Ubuntu の `nvidia-cuda-toolkit` は入れない。
- 電力のモードは `nvpmodel`、最大のクロックは `jetson_clocks`、使用状況は `tegrastats`。速さを比べるときは、電力のモードをそろえる。

次は [第5章 ツールの選び方](05-tool-selection.md) です。

## 出典

この章の説明は、次の資料を読んで、このリポジトリの言葉で書いたものです（文章・図の転載はしていません）。確認日はすべて 2026-12-04 です。

- Thor の仕様・特徴: [Jetson Thor の発表の技術記事（2025-08-25）](https://developer.nvidia.com/blog/introducing-nvidia-jetson-thor-the-ultimate-platform-for-physical-ai/)
- T4000 との比べ: [T4000 と JetPack 7.1 の技術記事（2026-01-05）](https://developer.nvidia.com/blog/accelerate-ai-inference-for-edge-and-robotics-with-nvidia-jetson-t4000-and-nvidia-jetpack-7-1/)
- T3000・T2000: [新しい Jetson Thor の部品の発表（2026-07-15）](https://blogs.nvidia.com/blog/2026/07/15/jetson-thor-robotics-edge-ai-agent/)（確認日 2026-12-05）
- JetPack 7.2 の新機能（MIG・Orin への土台の拡大）: [JetPack 7.2 の技術記事（2026-06-01）](https://developer.nvidia.com/blog/deploy-agentic-ready-ai-at-the-edge-with-memory-efficiency-in-nvidia-jetpack-7-2/)
- JetPack 7.2 の版の表: [JetPack 7.2 の配布のページ](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2)
- SBSA のインストーラ: [JetPack の主なページ](https://developer.nvidia.com/embedded/jetpack)
- JetPack 7 の構成の変化（SBSA・コンテナの名前）: [JetPack 7.0 の告知（NVIDIA の開発者のフォーラム）](https://forums.developer.nvidia.com/t/jetpack-7-0-jetson-linux-38-2-for-nvidia-jetson-thor-is-now-live/343128)
- 導入の流れ: [Jetson AGX Thor 開発キットの手引き（Quick Start）](https://docs.nvidia.com/jetson/agx-thor-devkit/user-guide/latest/quick_start.html)・[JetPack の部品の導入](https://docs.nvidia.com/jetson/agx-thor-devkit/user-guide/latest/setup_jetpack.html)・[Docker の設定](https://docs.nvidia.com/jetson/agx-thor-devkit/user-guide/latest/setup_docker.html)
- 版の確かめ方: [Isaac ROS の Getting Started](https://nvidia-isaac-ros.github.io/getting_started/index.html)
- Isaac ROS の JetPack への対応: [Isaac ROS のリリースノート](https://nvidia-isaac-ros.github.io/releases/index.html)
- 電力の管理: [Jetson Linux 39.2 の開発の手引きの、Thor の電力のページ](https://docs.nvidia.com/jetson/archives/r39.2/DeveloperGuide/SD/PlatformPowerAndPerformance/JetsonThor.html)・[tegrastats の説明](https://docs.nvidia.com/jetson/archives/r39.2/DeveloperGuide/AT/JetsonLinuxDevelopmentTools/TegrastatsUtility.html)
- 追加学習の GPU の目安: [Isaac GR00T の公式リポジトリ](https://github.com/NVIDIA/Isaac-GR00T)（このリポジトリの [`topics/gr00t.md`](../topics/gr00t.md#自分のロボットへの追加学習)）
