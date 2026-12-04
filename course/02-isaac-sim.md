# 第2章 Isaac Sim の仕組み

名前の手がかり: Isaac ＋ Sim〈simulation（模擬）の略〉

Isaac Sim は、NVIDIA のロボット向けのシミュレータです。この章では、Isaac Sim を動かせない人でも、中で何が起きているのかを説明できるように、Isaac Sim を形づくる部品（場面の記述・物理・センサー・拡張・外とのつなぎ方）と、その使い方を順に見ていきます。第3章で動かす道筋を選ぶとき、第6章でワークフローを組むときの土台になる章です。

- 前提: [第1章](01-overview.md)（3つの役割のうち、シミュレーションの役割）
- 確認日: 2026-12-04。確認日の時点の最新の正式な版は Isaac Sim 6.2.0（2026-10-14）です。説明は、最新の版の公式の文書（版の番号を明示していないページを含む）を土台にしています。
- この章にはコマンドの実行はありません（動かす道筋は第3章）。

## 0. 学習目標

1. Isaac Sim を形づくる5つの部品（OpenUSD の場面・物理・描画とセンサー・拡張・外とのつなぎ方）の役割を説明できる。
2. ロボットのモデル（URDF など）が、Isaac Sim の中でどう扱われるかを説明できる。
3. Isaac Sim が RT コアのある GPU を要件にしていることと、描画で作るセンサーとの関係を説明できる。
4. Isaac Sim の主な使い方（学習用データの合成・強化学習・ソフトウェアの試験・実機の計算機をつないだ試験）を区別できる。
5. Isaac Sim と Isaac Lab の関係を説明できる。

## 1. 全体像

![Isaac Sim の構成を下から積み上げた図。いちばん下に「場面（OpenUSD のステージ）」の帯があり、その上に「物理（PhysX または Newton。物理で作るセンサー〈IMU・接触〉）」と「描画（RTX の描画。描画で作るセンサー〈カメラ・LiDAR・レーダー〉）」が並ぶ。その上に「拡張と OmniGraph（機能を足す部品と、処理をつなぐグラフ）」の帯、いちばん上に「外とのつなぎ方（Python・ROS 2 Bridge）」の帯がある。右の列に、この上に載る使い方として「学習用データの合成（Replicator）」「ロボットの学習（Isaac Lab）」「ソフトウェアの試験（SIL）」「実機の計算機をつないだ試験（HIL）」が並ぶ](../img/course_isaac_sim.svg)

<details>
<summary>同じ図（mermaid版）</summary>

```mermaid
flowchart TB
    subgraph ISIM["Isaac Sim"]
        direction TB
        EXT["外とのつなぎ方<br>Python・ROS 2 Bridge"]
        GRAPH["拡張と OmniGraph<br>機能を足す部品と、処理をつなぐグラフ"]
        PHYS["物理<br>PhysX または Newton<br>物理で作るセンサー（IMU・接触）"]
        SENS["描画<br>RTX の描画<br>描画で作るセンサー（カメラ・LiDAR・レーダー）"]
        USD["場面<br>OpenUSD のステージ"]
        EXT --- GRAPH
        GRAPH --- PHYS
        GRAPH --- SENS
        PHYS --- USD
        SENS --- USD
    end
    subgraph USE["使い方"]
        direction TB
        SDG["学習用データの合成<br>Replicator"]
        LAB["ロボットの学習<br>Isaac Lab"]
        SIL["ソフトウェアの試験<br>SIL"]
        HIL["実機の計算機をつないだ試験<br>HIL"]
    end
    ISIM --> USE
```

</details>

図は下から読みます。すべての土台は、場面を記述した OpenUSD の「ステージ」です。物理の計算と描画の計算は、どちらもこのステージを読み書きし、センサーの値は、種類によって物理か描画のどちらかで作られます。その上で、機能を足す「拡張」と、処理をつなぐ「OmniGraph」が全体を動かし、Python のプログラムや ROS 2 のロボットのソフトウェアが外からつながります。右の列は、これらの部品を組み合わせた Isaac Sim の使い方です。公式の文書は、場面・物理の状態・センサー・意味の情報（物体のラベル）・グラフを、1つの実行の中にまとめて持つ、と説明しています。

以下、2〜6節で部品を下から順に、7節で使い方、8節で Isaac Lab との関係を説明します。

## 2. 場面の記述 — OpenUSD

**OpenUSD**（Universal Scene Description）は、3D の場面を記述するための形式です。もとは Pixar の 3D の映像の制作の流れの中心として作られたもので、映画やゲームの制作で、多くの人が同じ素材と場面を分担して作れるようにすることを狙っています。Isaac Sim は、場面のすべてを OpenUSD で持ちます。ロボット・床・棚・照明・カメラが、どれも OpenUSD の中の要素です。

OpenUSD の基本の考え方を、Isaac Sim を使うときに要る範囲で説明します。

- **ステージ（stage）**: 今開いている場面の全体。Isaac Sim の画面に映っているものは、すべてステージの中にある。
- **プリム（prim）**: ステージの中の1つ1つの要素。ロボットの1つのリンク（部品）、1つの照明、1台のカメラがそれぞれプリムで、`/World/Robot/arm_link1` のような道筋（パス）で木の形に並ぶ。
- **属性（attribute）**: プリムが持つ値。位置・大きさ・色・質量などがここに入る。物理やセンサーの設定も、プリムの属性として書かれる。
- **レイヤー（layer）**: 場面を複数のファイルに分けて重ねる仕組み。例えば、倉庫の建物のファイルの上に、ロボットのファイルと、条件を変えるための差分のファイルを重ねる。元のファイルを書き換えずに、場面の一部だけを変えられる。

Isaac Sim の場面の長さの単位は、既定でメートルです。一般に、CAD のデータはミリメートルで作られていることが多く、単位の換算をしないまま読み込むと、1,000 倍の大きさになる、といった食い違いが起きえます（この文はこのリポジトリの補足）。

### ロボットのモデルの読み込み

ロボットの形と関節は、ふつう URDF（ROS で広く使われるロボットの記述の形式）、MJCF（MuJoCo の形式）、CAD のデータで作られています。Isaac Sim は、これらを読み込む道具（インポーター）を持ち、OpenUSD に変換してステージに置きます。公式の文書は、URDF・MJCF・Onshape（クラウドの CAD）・USD からの読み込みを挙げています。

変換の後は、OpenUSD のプリムとして、関節の駆動の強さ（ゲイン）・摩擦・衝突の形などを調整します。シミュレーションと実機の差の多くは、この調整の段階で生まれます。第6章の5節で扱う「シミュレーションでうまくいったのに実機で動かない」問題（実機で失敗したときに戻る先）の原因を探すときも、まずここを見直します。

## 3. 物理 — PhysX と Newton

物理の計算は、ステージに書かれた質量・関節・衝突の形をもとに、物体がどう動くかを時間の刻みごとに計算する部分です。Isaac Sim は、物理の計算の部分として **PhysX**（NVIDIA の物理エンジン）を使い、確認日の時点の最新の文書では、**Newton**（NVIDIA が Google DeepMind・Disney Research とともに始めた、GPU で動く物理エンジン）も選べると説明しています。

PhysX で扱えるものとして、公式の文書は次を挙げています。

| 種類 | 何か | ロボットでの例 |
|---|---|---|
| 剛体（rigid body） | 形の変わらない物体 | 箱・部品・道具 |
| 関節機構（articulation） | 関節でつながった剛体の組 | ロボットの腕・脚・手 |
| 変形体（deformable） | 形の変わる物体 | 布・柔らかい物 |
| 粒子（particle） | 多数の小さな粒の集まり | 液体・粉 |

ロボットは「関節機構」として扱われます。関節機構は、関節でつながったリンクの組を、まとめて1つのものとして計算する仕組みです。PhysX の文書によれば、関節機構では、関節の角度からリンクの位置を求めるので、作りの上で関節の誤差が 0 になり、関節が外れる（つながりがずれる）ことがありません。

## 4. 描画とセンサー — なぜ RT コアが要るのか

Isaac Sim のセンサーは、計算の仕方で2つに分かれます。

- **描画で作るセンサー**: カメラ・LiDAR（レーザーで距離を測るセンサー）・レーダー。公式の文書によれば、RTX の LiDAR とレーダーは、描画のときに GPU の RTX のハードウェアで計算される。カメラの映像は、場面を描画して作る。
- **物理で作るセンサー**: IMU（加速度と角速度を測るセンサー）・接触のセンサーなど。物理の計算の結果から値を作る。

RTX の描画は、光線が物体に当たって跳ね返る様子を計算します（レイトレーシング）。この計算を速く行う専用の回路が、NVIDIA の GPU の **RT コア**です。Isaac Sim の要件のページは、「RT コアの無い GPU（A100・H100）は対応しない」と明記しています（理由までは書いていません。描画のセンサーが RTX のハードウェアを使うことからの、このリポジトリの説明です。また、画面を送るストリーミング〈第3章〉も、映像の符号化の回路〈NVENC〉の無い A100 では使えない、と別のページにあります）。A100 と H100 は学習には広く使われる強力な GPU ですが、Isaac Sim の計算機にはなりません。第1章で「学習とシミュレーションでは求める計算機の性格が違う」と書いたのは、この点です。

カメラの台数や解像度を増やすほど、描画の計算と GPU のメモリが増えます。要件のページは、GPU のメモリが 16 GB 未満だと、1 回の描画で合計 1,600 万画素を超えるような複雑な場面には足りないことがある、と注意しています。

## 5. 拡張と OmniGraph

Isaac Sim は、NVIDIA の **Omniverse**（3D の仮想の世界を作るための、NVIDIA のライブラリと道具の集まり）の上に作られたアプリケーションです。Omniverse のアプリケーションを組み立てる土台を **Omniverse Kit**（以下 Kit）と呼び、Isaac Sim は Kit の上に作られています。Isaac Sim は、機能の多くを**拡張（extension）**という部品として持っています。物理・センサー・ROS 2 とのつなぎ方・データの合成も、それぞれ拡張です。公式の文書は、拡張を「機能を足し、ほかの道具とつなぐためのもの」と説明しています。必要な拡張だけを有効にして使い、自分で作った拡張を足すこともできます。

**OmniGraph** は、処理を箱と線でつないで組み立てる仕組み（視覚的なスクリプト）です。例えば、「シミュレーションの1刻みごとに → カメラの画像を読み → ROS 2 のトピックとして送る」という処理を、プログラムを書かずに、箱をつなぐだけで作れます。ROS 2 とつなぐ設定の多くは、この OmniGraph で組み立てます。

## 6. 外とのつなぎ方 — Python と ROS 2

Isaac Sim は、画面で操作するだけでなく、外のプログラムから動かせます。

- **Python**: Isaac Sim の機能は Python から呼べます。場面を作る・シミュレーションを進める・センサーの値を読む、をすべてプログラムで書けるので、何百通りもの条件を自動で試すときや、画面の無い計算機（第3章のクラウドなど）で動かすときに使います。
- **ROS 2 Bridge**: Isaac Sim と、ROS 2 で作ったロボットのソフトウェアをつなぐ拡張です。シミュレーションの中のカメラ・LiDAR の値を ROS 2 のトピックとして送り、ROS 2 の側から来た速度や関節の指令を、シミュレーションの中のロボットに与えます。公式の文書は、移動ロボットの経路の計画（Nav2）や腕の動きの計画（MoveIt）とつないだ例を挙げています。

ROS 2 Bridge を使うと、ロボットのソフトウェアから見て、シミュレーションの中のロボットと実機が同じ形のデータをやり取りします。そのため、同じソフトウェアを、まずシミュレーションで確かめ、そのまま実機に移せます。これが次の節の「ソフトウェアの試験」「実機の計算機をつないだ試験」の土台です。

## 7. Isaac Sim の使い方

ここまでの部品を組み合わせた、Isaac Sim の主な使い方は次のとおりです。

| 使い方 | 何をするか | 主に使う部品 |
|---|---|---|
| 学習用データの合成（SDG） | 物体・照明・質感・カメラの位置を無作為に変えた場面を大量に作り、画像と正解のラベル（物体の位置・種類・深度など）を自動で書き出す。認識のモデルの学習に使う | Replicator（データの合成のための拡張・Python の API・道具の集まり） |
| ロボットの学習 | 強化学習・模倣学習で、ロボットの方策（観測から動作を決める規則）を学ばせる | Isaac Lab（8節） |
| ソフトウェアの試験（SIL） | ROS 2 などで作ったロボットのソフトウェアを、普通の計算機の上で、シミュレーションの中のロボットにつないで確かめる | ROS 2 Bridge |
| 実機の計算機をつないだ試験（HIL） | ロボットに載せる計算機（Jetson など）をシミュレーションにつなぎ、実機の計算機の上でソフトウェアを動かして確かめる | ROS 2 Bridge |
| 自動の試験（CI/CD） | ソフトウェアを変えるたびに、決まった場面での試験を自動で回す | Python、画面の無い実行 |

**SIL**（Software in the Loop）と **HIL**（Hardware in the Loop）の違いは、ソフトウェアがどの計算機の上で動くかです。SIL では、ソフトウェアも Isaac Sim と同じ（または同じ種類の）普通の計算機で動きます。HIL では、ソフトウェアはロボットに載せる本番の計算機（この教材では Jetson Thor）で動き、センサーの値と指令だけがネットワーク越しに Isaac Sim とやり取りされます。HIL では、本番の計算機の速さで間に合うか、Thor 向けに変換したモデルが正しく動くかまで確かめられます。第6章のワークフローでは、SIL → HIL → 実機の順に進めます。

## 8. Isaac Sim と Isaac Lab の関係

**Isaac Lab** は、ロボットの学習（強化学習・模倣学習）のための枠組みです。多数の仮想のロボットを GPU の上で同時に動かし、学習を速くします。長く Isaac Sim の上に作られてきましたが、確認日の時点の最新の版の Isaac Lab 3.0（2026-10-20 に正式な版。Isaac Sim 6.2 に対応）では、関係が変わりました。

- 物理の計算・描画・可視化の部分を、それぞれ別に選べるようになった。
- リリースの説明によれば、Isaac Lab の多くの使い方は、Isaac Sim（その土台の Omniverse Kit）を入れずに動かせる。Isaac Sim なしで使える部分として、Newton の物理、Newton のカメラの描画、いくつかの可視化の道具、追加の部品として入れる Kit を使わない PhysX と RTX の描画（OV PhysX・OV RTX）が挙げられている。
- Isaac Sim が要るのは、Isaac Sim の PhysX や RTX の描画、ROS とつなぐ仕組み、XR（仮想現実・拡張現実）の機器での遠隔操作、ストリーミング（画面を遠くへ送る仕組み。第3章の5節）、Kit の道具などを使う場合（リリースの説明の例示で、すべてを挙げた一覧ではない）。

「Isaac Sim の PhysX・RTX」と「OV PhysX・OV RTX」の違いは、Kit（つまり Isaac Sim のアプリケーション）の上で動かすか、Kit を使わずに部品として Isaac Lab から直接呼ぶか、です。

つまり、「ロボットの方策を強化学習で学ばせたい」なら、カメラの観測を使う場合も含めて、Isaac Sim を入れずに Isaac Lab で始める道があります（どの課題がどの物理・描画の組み合わせに対応するかは、課題ごとに違います）。一方、ROS 2 のソフトウェアをつないだ試験（7節の SIL・HIL）には、Isaac Sim が要ります。どちらを選ぶかは、第3章（動かす道筋）と第5章（ツールの選び方）で扱います。Isaac Lab の使い方の詳細は、[`topics/isaac-lab.md`](../topics/isaac-lab.md) にまとめています（同ファイルの版の記述は、Isaac Lab 3.0 が先行の版だった 2026-10-18 の時点のものです）。

## 9. まとめ

- Isaac Sim の土台は、場面を記述する OpenUSD のステージ。ロボットのモデル（URDF・MJCF・CAD）は、読み込みのときに OpenUSD に変換される。単位は既定でメートル。
- 物理は PhysX（と Newton）が、カメラ・LiDAR・レーダーは描画が計算する。Isaac Sim は RT コアのある GPU を要件にしている（A100・H100 は対応しない。描画のセンサーが RTX のハードウェアを使うことが理由と考えられる、というのはこのリポジトリの説明）。
- 機能は拡張として足し、処理は OmniGraph でつなぎ、Python と ROS 2 Bridge で外から動かす。
- 使い方は、学習用データの合成・ロボットの学習・SIL・HIL・自動の試験。SIL と HIL の違いは、ソフトウェアが動く計算機。
- Isaac Lab 3.0 では、多くの使い方が Isaac Sim なしで動く（Newton の物理と描画、Kit を使わない PhysX・RTX）。Isaac Sim の RTX の描画、ROS 2 とのつなぎ、XR の遠隔操作、ストリーミングなどには Isaac Sim が要る。

次は [第3章 Isaac Sim を動かす道筋](03-running-isaac-sim.md) です。

## 出典

この章の説明は、次の資料を読んで、このリポジトリの言葉で書いたものです（文章・図の転載はしていません）。確認日はすべて 2026-12-04 です。

- Isaac Sim の概要（読み込める形式、PhysX と Newton、使い方）: [What Is Isaac Sim?](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html)
- 構成（OpenUSD・単位・物理の拡張・RTX のセンサー・OmniGraph・Replicator・ROS 2 Bridge・SIL・HIL・CI/CD）: [Reference Architecture](https://docs.isaacsim.omniverse.nvidia.com/latest/introduction/reference_architecture.html)
- RT コアと GPU のメモリの注意: [Isaac Sim の要件のページ](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html)
- 最新の版: [Isaac Sim のリリースの一覧（GitHub）](https://github.com/isaac-sim/IsaacSim/releases)・[Isaac Lab のリリースの一覧（GitHub）](https://github.com/isaac-sim/IsaacLab/releases)
- Isaac Lab 3.0 の構成の変化: [Isaac Lab のリリースの一覧（GitHub）](https://github.com/isaac-sim/IsaacLab/releases)（このリポジトリの [`topics/isaac-lab.md`](../topics/isaac-lab.md#版の選び方)）
- OpenUSD の用語（ステージ・プリム・属性・レイヤー）: [OpenUSD の用語集](https://openusd.org/release/glossary.html)
- OpenUSD の生い立ち: [OpenUSD の紹介のページ](https://openusd.org/release/intro.html)
- 関節機構で関節が外れないこと: [PhysX の文書（Articulations）](https://nvidia-omniverse.github.io/PhysX/physx/5.6.1/docs/Articulations.html)
- ストリーミングと A100: [Livestream Clients](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/manual_livestream_clients.html)
- Newton の始まり: このリポジトリの [`topics/simulator.md`](../topics/simulator.md#newton)（確認日 2026-10-17）
